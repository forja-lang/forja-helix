# forja-helix

Configuración de Helix para Forja (fa): lenguaje, gramática tree-sitter, queries, LSP `forja-lsp` y tema **Forja** con la paleta de la app.

## Instalación

1. Copiá `languages.toml` y fusioná su contenido en `~/.config/helix/languages.toml`.
2. Copiá `runtime/queries/forja/` a `~/.config/helix/runtime/queries/forja/`.
3. Copiá `themes/forja.toml` a `~/.config/helix/themes/forja.toml`.
4. Compilá la gramática:

```bash
hx --grammar fetch
hx --grammar build
```

5. En `~/.config/helix/config.toml`: `theme = "forja"`.

Helix inicia `forja-lsp` automáticamente si está en `PATH`.

## Comandos

Helix no tiene plugins; los comandos se pueden ejecutar con `:sh`:

```text
:sh forja ejecutar %
:sh forja compilar %
:sh forja aot %
:sh forja transmitir %
```

## Paleta

| Token | Color |
|---|---|
| keyword | `#ff8c69` |
| type | `#82b1ff` |
| function | `#ffd666` |
| string | `#a3e68f` |
| number | `#ffb74d` |
| comment | `#8e807a` |
| operator/punctuation | `#b0a09a` |
| variable | `#f5ede8` |
| fondo | `#080607` |
