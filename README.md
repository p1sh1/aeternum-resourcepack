# AETERNUM resource packs

Repo estático para servir el resource pack del servidor AETERNUM vía GitHub Pages.

- `pack.zip` → el resource pack final (lo arma el administrador con los modelos/texturas).
- URL pública (GitHub Pages): `https://<usuario>.github.io/<repo>/pack.zip`

Para usarlo en el servidor, en `server.properties`:

```properties
resource-pack=https://<usuario>.github.io/<repo>/pack.zip
resource-pack-sha1=<sha1 del zip>
require-resource-pack=false
```

Cuando se actualiza el pack hay que actualizar `resource-pack-sha1` (y opcionalmente la URL)
para que los clientes lo vuelvan a descargar.
