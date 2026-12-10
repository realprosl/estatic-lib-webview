# webview

Ventana de escritorio con vista web (webview 0.12.0 sobre WebKitGTK) y puente
JavaScript ↔ Estatic. Librería para el dialecto [Estatic](https://github.com/realprosl/estatic_ts).
Solo Linux. Antes era el módulo `estatic:webview` del runtime.

## Instalar

```sh
etsc install https://github.com/realprosl/estatic-lib-webview          # la última versión vX.Y.Z
etsc install https://github.com/realprosl/estatic-lib-webview 0.1.0
```

Necesita `pkg-config`, `libgtk-3-dev` y `libwebkit2gtk-4.1-dev`:

```sh
sudo apt install g++ pkg-config libgtk-3-dev libwebkit2gtk-4.1-dev
```

## Usar

```ts
import { configure, serveDirectory, runAsync, quit } from "webview/webview";

serveDirectory("dist"); configure("Mi app", 900, 650, false);
runAsync(async (name: string, payload: string): Promise<string> => {
  if (name == "quit") quit();
  return "hola " + payload;
});
// En la página: await window.estatic("saludar", "Ana")
```

- `run` recibe un callback síncrono; `runAsync`, uno `async` (un solo hilo, sin paralelismo). Llámalas desde código síncrono.
- La web se sirve desde una carpeta (`serveDirectory`), embebida en el binario (`addAssetChunk`, ver `examples/embed`) o desde una URL (`useUrl`).
- Con `ESTATIC_WEBVIEW_BROWSER=1` no abre ventana: imprime una URL local.
- Su código C++ (`native/`) se compila una vez a un `.a` en `.estatic-build/` y se enlaza con GTK/WebKitGTK solo si importas el módulo.

Ejemplos en [`examples/`](./examples).

## Publicar una versión

```sh
git tag v0.1.0 && git push --tags
```
