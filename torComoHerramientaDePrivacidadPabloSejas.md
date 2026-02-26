# Tor Browser y exploración controlada de la red Tor (Guía práctica)

---

## PASO 1 — Descargar Tor Browser (fuente oficial)

Abrir navegador normal (Firefox).

Acceder a:

```
https://www.torproject.org/download/
```

Descargar **Tor Browser para Linux (64-bit)**.

El archivo descargado será similar a:

```
tor-browser-linux-x86_64-XX.X.tar.xz
```

---

## PASO 2 — Extraer el archivo

Abrir terminal y entrar en la carpeta de descargas:

```bash
cd ~/Descargas
```

Extraer:

```bash
tar -xf tor-browser-linux-x86_64-*.tar.xz
```

Se creará una carpeta:

```
tor-browser
```

---

## PASO 3 — Ejecutar Tor Browser

Entrar en la carpeta:

```bash
cd tor-browser
```

Ejecutar:

```bash
./start-tor-browser.desktop
```

Primera ejecución:

- Pulsar **Conectar**
    
- Esperar a que se establezca el circuito Tor
    

Mensaje esperado:

```
Congratulations. This browser is configured to use Tor.
```

![[Pasted image 20260226001808.png]]

---

## PASO 4 — Verificación de funcionamiento

Dentro de Tor Browser abrir:

```
https://check.torproject.org
```

Resultado esperado:

```
✔ You are using Tor
```

Observar:

- IP distinta a la real
    
- país diferente habitualmente


![[Pasted image 20260226003441.png]]

---

## Enlaces y recursos útiles en Tor (uso civil y técnico)

### Buscadores y verificadores

DuckDuckGo (onion oficial):

```
https://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion
```

![[Screenshot from 2026-02-26 01-33-18.png]]

---

### Directorios de enlaces

The Hidden Wiki (versión moderada):

```
http://zqktlwiuavvvqqt4ybvgvi7tyo4hjl5xgfuvpdf6otjiycgwqbym2qad.onion
```

ONION.live:

```
https://onion.live
```

Tor.link (directorio y monitor de servicios onion):

```
https://tor.link
```

---

### Sitios técnicos y proyectos legítimos

Debian (mirror onion):

```
http://5ekxbftvqg26oir5wle3p27ax3wksbxcecnm6oemju7bjra2pn26s3qd.onion
```

Qubes OS:

```
http://qubesosfasa4zl44o4tws22di6kepyzfeqv3tg4e3ztknltfxqrymdad.onion
```

Riseup:

```
https://riseup.net
http://vww6ybal4bd7szmgncyruucpgfkqahzddi37ktceo3ah7ngmcopnpyyd.onion
```

---

## OnionShare

OnionShare permite:

- Compartir archivos de forma anónima
    
- Recibir archivos mediante buzón seguro
    
- Chat privado
    
- Hospedar una web temporal accesible solo por Tor

La transferencia es directa entre equipos usando servicios onion.

Proyecto:

```
https://onionshare.org
```

---

## ACTIVIDAD 1 — Comparativa Navegador normal vs Tor Browser

### 1.1 Comparación de IP

Navegador normal:

```
https://check.torproject.org/
https://icanhazip.com/
```

![[Pasted image 20260226013528.png]]

![[Pasted image 20260226013547.png]]


Tor Browser:

- usar el mismo verificador

![[Pasted image 20260226013628.png]]

![[Screenshot from 2026-02-26 01-37-14.png]]

Resultado esperado:

- IP diferente

- país distinto


---

### 1.2 Comparación de idioma/región

Abrir en ambos navegadores:

```
https://www.wikipedia.org/
```

Respuesta a:

- idioma detectado
	Normal: Español
	Tor: Inglés
- si pide seleccionar idioma


---

### 1.3 Huella digital del navegador (fingerprint)

Abrir en ambos:

```
https://coveryourtracks.eff.org/
```

Comparar:

- nivel de unicidad
- datos recopilados

Navegador normal

![[Pasted image 20260226014058.png]]

Tor

![[Screenshot from 2026-02-26 01-41-09.png]]


---

## ACTIVIDAD 2 — Análisis de cabeceras HTTP

### 2.1 Ver cabeceras

Abrir en ambos navegadores:

```
https://httpbin.org/headers
```

Navegador:

![[Pasted image 20260226014202.png]]

Tor:

![[Screenshot from 2026-02-26 01-42-16.png]]