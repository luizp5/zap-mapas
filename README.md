# Mapas de rotas do Brasil

Mapas prontos para o [Valhalla](https://github.com/valhalla/valhalla) 3.9, por região do Brasil. Os arquivos ficam em
[Releases](../../releases/tag/mapas).

Cada região tem um `<região>.txt` (data, tamanho e sha256) e uma ou mais partes `<região>-<data>.tar.gz.N`. Para montar:

```sh
cat centro-oeste-*.tar.gz.* | gzip -dc > mapa.tar
```

## Dados e licença

© [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors. Os mapas são derivados dos dados do OpenStreetMap,
obtidos na [Geofabrik](https://download.geofabrik.de/south-america/brazil.html), e distribuídos sob a mesma licença:
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Quem usar precisa mostrar o crédito ao
OpenStreetMap.
