# Firefox confinat amb contenidors

Aquest petit projecte mostra com executar el navegador **Firefox** dins d’un contenidor minimitzant riscos de seguretat.

**Autor:** Angel Galindo Muñoz

**Data:** 7/12/2025

**Repositori:** [https://github.com/zoquero/firefox-confinat](https://github.com/zoquero/firefox-confinat)

## Descripció

### Quina és la necessitat?
Si navegant accedim a un lloc maliciós i un antivirus no atura els atacs existeix el risc que el navegador sigui compromès. Si això passa en el sistema *host*, l’atacant podria utilitzar la sessió de l'usuari per a:

* Llegir o modificar fitxers del sistema.
* Veure processos i informació sensible.
* Escalar privilegis.

**Objectiu:** Aïllar el navegador en un contenidor perquè:

* No pugui accedir al filesystem del *host*.
* No pugui veure processos del *host*.
* No tingui privilegis per fer modificacions, ni tan sols sobre el contenidor

Aquest document mostra com resoldre-ho aïllant el navegador amb *rootless podman*.

---

### Avantatges d'aïllar-ho amb *rootless podman*

* Permet aconseguir que el contenidor corri com un usuari **no privilegiat**. Evitar l'ús de *root* al contenidor en millora la seguretat
* No hi ha accés directe al *host* ni risc d'escalada de privilegis.
* Cada execució comença des d’un estat inicial "*congelat*" (immutable), tant del navegador com de totes les seves dependències
* Opcionalment podem fer que la carpeta HOME de l'usuari amb el que corre el navegador al contenidor sigui **persistent** per a que se li mantingui configuració, descàrregues i historial del navegador i puguem accedir fàcilment a les descàrregues des del *host*.
* Podman és compatible amb imatges OCI i ofereix una experiència similar sense dimonis privilegiats.
* Evitem l'ús de Docker, doncs Ubuntu prioritza l'estabilitat i als seus repositoris solen tenir versions antigues, no les recomanades, això pot limitar capacitats i complicar manteniment i seguretat. A més certs programaris relacionats de Docker ja NO són software lliure.
* Aquí no ho utilitzarem, però podman permet mapejar els UID/GID del contenidor a subUID/subGID del teu usuari *host*.

**Important:** Aquest aïllament **no ha de generar una falsa sensació de seguretat**. Encara cal:

- Valorar els riscos de seguretat.
- Mantenir el sistema actualitzat, tant el *host* com la imatge del contenidor.
- Utilitzar antivirus i altres mesures preventives al *host*.

---

## Com confinar Firefox en un contenidor amb *rootless podman*

### Pas 1) Instal·lació de paquets al *host*
Instal·lem els paquets al *host*:

* *buildah* per a construir la imatge del contenidor
* *podman* per a executar el contenidor

```
sudo apt-get install buildah podman
```

---

### Pas 2) Construcció de la imatge de contenidors
Creem una imatge de contenidors basada en Debian amb Firefox.

És recomanable guardar aquestes comandes a un fitxer com **bin/construeix_firefox_confinat.sh** i donar-li permís d'execució doncs facilitarà la reconstrucció en qualsevol moment.

Utilitzem Debian com a imatge base. No utilitzem Ubuntu doncs utilitza snapd per a executar Firefox i resulta incompatible amb **rootless podman**.


```
#!/usr/bin/bash
NOM_IMATGE=firefox-confinat:latest
IMATGE_BASE=debian:bookworm-slim

# 1. Iniciació d'un nou contenidor basat en Debian
BUILD_CONTAINER=$(buildah from $IMATGE_BASE)

# 2. Configuració de la zona horària, l'idioma i instal·lació dels paquets
buildah run $BUILD_CONTAINER -- bash -c " \
  # Fixa la zona horària i desactiva la interactivitat
  export DEBIAN_FRONTEND=noninteractive; \
  export TZ='Europe/Madrid'; \

  apt update && \

  # Paquets de sistema, Firefox i locale
  # Utilitzem el 'Firefox Extended Support Release':
  apt install -y tzdata locales wget xauth libdbus-1-3 libnss3 libasound2 libglib2.0-0 \
    libcanberra-gtk-module dbus-x11 firefox-esr firefox-esr-l10n-ca && \

  # Zona horària
  ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && \
  dpkg-reconfigure -f noninteractive --force tzdata && \

  # Locales en català
  sed -i 's/^# *ca_ES.UTF-8/ca_ES.UTF-8/' /etc/locale.gen && \
  locale-gen ca_ES.UTF-8 && \
  update-locale LANG=ca_ES.UTF-8 LANGUAGE=ca:es LC_ALL=ca_ES.UTF-8 && \

  # Política per forçar català a Firefox (opcional)
  mkdir -p /usr/lib/firefox-esr/distribution && \
  cat > /usr/lib/firefox-esr/distribution/policies.json <<'EOF'
{
  \"policies\": {
    \"RequestedLocales\": [\"ca\"],
    \"AppLocale\": \"ca\"
  }
}
EOF

  # Comprovació final del binari per detectar si quelcom ha fallat:
  which /usr/bin/firefox-esr || { echo 'ERROR: Binari de Firefox no trobat.' >&2; exit 1; } && \

  rm -rf /var/lib/apt/lists/*"

buildah config \
  --env LANG=ca_ES.UTF-8 \
  --env LANGUAGE=ca:es \
  --env LC_ALL=ca_ES.UTF-8 \
  $BUILD_CONTAINER

# 3. Definició de la configuració de l'inici amb la RUTA COMPLETA (Shell Form)
buildah config --cmd "/usr/bin/firefox-esr" $BUILD_CONTAINER

# 4. Guarda la imatge, sobreescrivint l'antiga, si n'hi havia
buildah commit $BUILD_CONTAINER $NOM_IMATGE

# 5. Neteja
buildah rm $BUILD_CONTAINER

```

---

### Pas 3) Execució del contenidor
Executem el contenidor amb aquestes comandes. És recomanable guardar-les a un fitxer com **bin/inicia_firefox_confinat.sh** i li'n donis permís d'execució doncs després ho podràs aprofitar per a fer-te una *entrada d'escriptori* :


```
#!/usr/bin/bash

# Imatge creada amb Buildah
FIREFOX_IMAGE="localhost/firefox-confinat:latest"
# Carpeta pel firefox confinat al host
CARPETA_PERSISTENT_HOST=$HOME/firefox-confinat-llar
# Nom d'usuari dins del contenidor
USERNAME=convidat
# Carpeta llar de l'usuari dins del contenidor
CONTAINER_ROOT_DIR="/$USERNAME"
GROUPNAME=$USERNAME
NOM_CONTENIDOR=firefox-confinat

if [ ! -d "$CARPETA_PERSISTENT_HOST" ]; then
  echo "Creem la carpeta persistent $CARPETA_PERSISTENT_HOST"
  mkdir -p  "$CARPETA_PERSISTENT_HOST"
  chmod 700 "$CARPETA_PERSISTENT_HOST"
fi

echo "Iniciant Firefox confinat amb Podman..."

# Nota: No cal redefinir el display:
# export DISPLAY="${DISPLAY:-:0}"

# Concedim permís de visualització al sistema X de l'usuari local.
xhost +local:$(id -un) > /dev/null

# Executem el contenidor:
podman run --rm \
    --name $NOM_CONTENIDOR \
    --userns=keep-id \
    --security-opt=no-new-privileges \
    -e DISPLAY=$DISPLAY \
    -e HOME=$CONTAINER_ROOT_DIR \
    -v /tmp/.X11-unix:/tmp/.X11-unix \
    -v "$CARPETA_PERSISTENT_HOST:$CONTAINER_ROOT_DIR" \
    $FIREFOX_IMAGE \
    /usr/bin/firefox-esr

echo "Firefox ha finalitzat."
```

---

## Algunes operacions útils relacionades:

### Com actualitzar el navegador i tot el contenidor

Quan vulguis actualitzar Firefox i tot el programari sota ell només cal repetir la secció de construcció de la imatge, doncs la sobre-escriu. Si has guardat les comandes a un script pots executar-lo i les següents execucions del contenidor ja utilitzaran la nova imatge.

```
bin/construeix_firefox_confinat.sh
```

---

### Com iniciar un shell al mateix contenidor on està corrent Firefox

És molt útil per depuració i per satisfer curiositats:
```
podman exec -it firefox-confinat /bin/bash
```

---

### Com accedir a la carpeta de descàrregues del contenidor des del *host*
Les descàrregues fetes des del navegador quedaran a alguna carpeta com:
```
$HOME/firefox-confinat-llar/Baixades
```

---

### Algunes comandes útils de podman

* Com llistar tots els contenidors d'aquest usuari del *host*, siguin iniciats o aturats:
```
podman ps -a
```
* Com llistar un contenidor iniciat:
```
podman ps --filter name=firefox-confinat
```
* Com llistar les imatges:
```
podman images
```
* Com llistar els volums:
```
podman volume ls
```
* Com llistar les xarxes:
```
podman network ls
```
* Informació general de podman:
```
podman info
```

---

### Com veure l'espai ocupat pel contenidor al *host*

Una diferència interessant entre Docker i podman és que, com a podman els contenidors són processos que els executa l'usuari (no el root) les seves dades són dades de l'usuari i les crea a la carpeta de l'usuari, en concret a la carpeta:
```
~/.local/share/containers/
```

Hi trobaràs les capes que formen les *imatges* en format OverlayFS, també hi trobaràs les metadades i configuració sobre contenidors, imatges, volums, etc.

Fes un ull al resultat de la comanda
```
podman info | grep -A3 "store"
```

Si utilitzes Docker, en canvi, tota aquesta informació la trobaràs estructurada a una carpeta com */var/lib/docker* , única per a tots els usuaris del sistema.

---

### Com integrar-ho amb GNOME (enllaç al Dash)
Pots associar-hi una icona a GNOME i que aparegui al *Dash* com una aplicació més, que aparegui quan cerques aplicacions del *Dash* com "***Firefox confinat***" i que puguis fixar-la al *Dash* si ho prefereixes. Per a aconseguir-hi has de crear un fitxer `.desktop`:

```
vim ~/.local/share/applications/firefox-confinat.desktop
```

Contingut del fitxer (canvia-hi el *TEU_USUARI* , només accepta rutes absolutes):

```
[Desktop Entry]
Version=1.0
Name=Firefox confinat
Comment=Navegador Firefox confinat amb Podman
Exec=/home/TEU_USUARI/bin/inicia_firefox_confinat.sh
Terminal=false
Type=Application
Icon=firefox
Categories=Network;WebBrowser;
```

---

### Com fer-ho des de Windows
No ho he provat, però hauria de poder-se fer utilitzant el **Windows Subsystem for Linux** versió 2 (**WSL2**).

Probablement requereixi establir alguna configuració a l'entorn abans d'invocar a *podman*, doncs WSLg (Windows Subsystem for Linux GUI) integra Wayland, X11 i PulseAudio perquè les apps GUI de Linux apareguin com finestres natives de Windows i aquests 3 components s'exposen dins WSL mitjançant sockets:

```
export DISPLAY=:0
export WAYLAND_DISPLAY=wayland-0
export XDG_RUNTIME_DIR=/mnt/wslg/runtime-dir
export PULSE_SERVER=/mnt/wslg/PulseServer
```

Si algú m'ajuda a provar-ho ho actualitzaré.

---

### Com generar un PDF a partir d'aquest MarkDown

Es pot fer instal·lant un conversor com pandoc i un motor LaTeX:
```
sudo apt-get install pandoc wkhtmltopdf texlive texlive-xetex texlive-latex-extra
```

A continuació es pot generar el PDF fent:

```
pandoc README.md -o README.pdf --toc
```
