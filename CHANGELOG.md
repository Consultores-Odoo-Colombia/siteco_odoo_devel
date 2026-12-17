# Changelog — imagen ghcr.io/consultores-odoo-colombia/odoo18-ce

Hasta v2.8.0 se publicó en ghcr.io/juanca2918/odoo18-ce (cuenta personal); ya no se usa.

## v2.8.2 — 2026-12-17

### Añadido
- `qifparse==0.5` en `requirements.txt`. `base_accounting_kit` (Cybrosys) la declara en
  `external_dependencies` y sin ella Odoo no deja instalarlo: *"External dependency qifparse
  not installed"* (visto en fruversabaneta). `openpyxl` y `ofxparse` ya estaban.

## v2.8.1 — 2026-12-11

### Corregido
- **Reportes sin encabezado ni pie de página desde v2.7.0.** La imagen instalaba `wkhtmltopdf`
  de apt (0.12.6 sin qt parchado), que ignora `--header-html`/`--footer-html` y avisa
  *"not support using unpatched qt"*. Ahora instala `wkhtmltox_0.12.6.1-3.bookworm_amd64.deb`
  de wkhtmltopdf/packaging, con su sha256 verificado en el build, y el build falla si
  `wkhtmltopdf --version` no dice "with patched qt".

## v2.8.0 (republicada en la organización) — 2026-12-03

### Cambiado
- El CI publica en `ghcr.io/consultores-odoo-colombia/odoo18-ce` con `GITHUB_TOKEN`; el label
  `org.opencontainers.image.source` apunta al repo de la organización.
- El CI pasa `IMAGE_VERSION` y `VCS_REF` al build para que los labels digan qué contiene.
- `docker-compose.yml` monta el volumen `odoo-distribuidor` en `/mnt/distribuidor-addons` y usa
  la imagen de la organización. Sigue sin Redis.

## v2.8.0 — 2026-11-21

### Añadido
- `/mnt/distribuidor-addons` al final de `addons_path`: carpeta de módulos propios del
  distribuidor (volumen `odoo-distribuidor` que monta siteco-soluciones). Va de último,
  así un módulo con el mismo nombre que uno de Siteco o del núcleo queda ignorado.
- El entrypoint agrega esa ruta al `odoo.conf` ya generado de instancias existentes,
  sin regenerar el resto (no hace falta `FORCE_RECONFIG=1`).
- No se instala `requirements.txt` del distribuidor: solo el de `/mnt/extra-addons`.

## v2.7.0 — 2026-10-26

### Corregido
- **Core de Odoo más viejo desde v2.4.** v2.2/v2.3 copiaban `/opt/odoo` desde una etapa
  de build que clonaba odoo/odoo 18.0 en ese momento (2026-05-28). Desde v2.4 el
  Dockerfile hace `COPY . /opt/odoo` del árbol de `despliegue_prod`, que era un snapshot
  de odoo/odoo 18.0 en `a6e0ff92ff` (2026-01-22). Resultado: 614 addons en vez de 622+ y
  `ubl_21_common.py` sin `cac:CorporateRegistrationScheme`, por lo que
  `l10n_co_electronic_invoice_self` fallaba con *"The following child node is not
  defined in the template: …/cac:PartyLegalEntity/cac:CorporateRegistrationScheme"*.
- Core re-sincronizado con odoo/odoo 18.0 `c3a89a815e` (2026-10-26): 628 addons,
  incluye `pos_edi_ubl`, `l10n_pl_edi`, `account_peppol_response`…; sale `website_twitter`.
  Se conservan los parches de Siteco: `xmlsig`/`xmltodict` en `requirements.txt` y las
  fuentes Noto locales en `addons/web/static/fonts`.
- El label `org.opencontainers.image.version` decía `2.5.0` en v2.6.x; ahora se pasa en el build.

### Añadido
- `scripts/verify-core.sh`, ejecutado en el Dockerfile tras el `COPY`: el build falla si
  falta `CorporateRegistrationScheme` en `PartyLegalEntity`, si falta un addon crítico
  (`account_edi_ubl_cii`, `l10n_co`, `l10n_co_pos`, `point_of_sale`, `pos_restaurant`,
  `pos_edi_ubl`), si hay menos de 622 addons o si `CORE_UPSTREAM_COMMIT` es anterior al
  mínimo fijado en el script.
- `CORE_UPSTREAM_COMMIT`: hash y fecha del odoo/odoo 18.0 usado.
- Labels `org.opencontainers.image.revision` y `siteco.odoo.upstream_commit`.
- `.gitattributes` para que los scripts que corren en Linux conserven LF.
- Se versionan en git el Dockerfile, entrypoint, `docker/odoo.conf`, compose y
  `.dockerignore` con los que se construyeron v2.4–v2.6.2 (estaban sin commitear).

### Cómo construir
```bash
git -c core.autocrlf=false archive --format=tar HEAD | docker build --platform linux/amd64 \
  --build-arg IMAGE_VERSION=2.7.0 \
  --build-arg VCS_REF=$(git rev-parse HEAD) \
  --build-arg ODOO_UPSTREAM_COMMIT=$(cut -d' ' -f1 CORE_UPSTREAM_COMMIT) \
  -t ghcr.io/juanca2918/odoo18-ce:siteco-odoo-v2.7.0 -
```
Se construye desde `git archive` (no desde la carpeta) para que en Windows no entren
finales de línea CRLF ni archivos sin commitear en la imagen.

### Re-sincronizar el core en el futuro
1. `git fetch upstream 18.0`
2. Aplicar `git diff --binary <commit en CORE_UPSTREAM_COMMIT> upstream/18.0` encima.
3. Actualizar `CORE_UPSTREAM_COMMIT` y subir `MIN_CORE_DATE` en `scripts/verify-core.sh`.
