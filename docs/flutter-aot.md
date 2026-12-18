# Flutter AOT analysis (`libapp.so`)

## Tooling

- [blutter](https://github.com/worawit/blutter) commit `4a60ac648bf448c5a7596437243bcd0b9376fdf0`, built locally on macOS with Homebrew `cmake`, `ninja`, `pkgconf`, `icu4c`, `capstone 5.0.9`.
- Input: `lib/arm64-v8a/libapp.so` and `libflutter.so` from `cu.xetid.apk.enzona-v20003.apk`.
- Detected by `extract_dart_info.py`: Dart `3.3.4`, snapshot hash `ee1eb666c76a5cb7746faf39d0b97547`, flags `product no-code_comments no-dwarf_stack_traces_mode no-lazy_dispatchers dedup_instructions no-tsan no-asserts arm64 android compressed-pointers null-safety`.
- Command: `python3 blutter.py <dir with libapp.so+libflutter.so> .workspace/blutter-out`.
- Output stays local in `.workspace/blutter-out/` (git-ignored): `asm/` (annotated ARM64 per Dart library), `pp.txt` (object pool), `objs.txt`, `blutter_frida.js`, `ida_script/`.

## Results

The build is **not** obfuscated: original library URLs, class, method and field names are present.

- 1,855 Dart libraries disassembled; 778 belong to the app package `package:apkenzona/` (~970k asm lines).
- App layout: `main.dart`, `app/routes`, `app/core`, `app/widgets` and 21 feature modules under `app/modules/` (`account`, `transfer`, `etecsa`, `scanear`, `card`, `gift`, `tax_service`, `cuban_email`, `electricity_service`, `transaction`, `gas_service`, `social_organizations`, `common`, `home`, `friends`, `bank_account`, `bulevar`, `donation`, `security`, `notification_service`). Modules follow the GetX `bindings/controllers/data/domain/views/widgets` pattern.
- Third-party packages seen in `asm/` are listed in [app/pubspec.yaml](../app/pubspec.yaml). Versions are not recoverable from the snapshot; the direct/transitive split is inferred.

### Endpoints from the object pool (`pp.txt`)

Hosts: `api.enzona.net` (API gateway), `identity.enzona.net` (WSO2 Identity Server; OAuth2 redirect `http://apk-callback`, `sp=admin_ppago-apk_PRODUCTION&tenantDomain=carbon.super`), `media.enzona.net`, `service-core.enzona.net/atm`, `buscador.enzona.net`, `util.enzona.net/enzona.apk`, `api.apklis.cu`.

`api.enzona.net` paths: `account/v1.0.0/account{,/authentication,/password,/verify,/TOTP/init,/TOTP/disable,/paymentpassword/reset,/phone/code/number,/phone/verified}`, `cards/v1.0.0/cards/default`, `coremz/1.0.2/{card,card/card/activate/pin,help/contacts,qr/postFincimex,transfer/fincimex,api/account/updateAnyToUser}`, `transfer/v1.0.0/transfer/{account,card}`, `qr/v1.0.0/qr/account`, `payment/v1.0.0/payments/vendor/code`, `invoice/v1.0.0/{client-id,invoice/payment}`, `nomenclator/v1.0.0/nomenclator/{banks,coordinates}`, `recipent/1.0.1/recipient/{add,setRecipient}`, `contact/1.0/api/account/{contact-add,contact-remove-request}`, `bulevar/1.0/tiendas/allTiendas`.

The pool only holds literal strings; paths built at runtime by concatenation are not listed here.

## Dart source reconstruction status

Not started in `app/lib/`. A first parallel pass stopped at an API usage limit before writing any reconstructed file. Only `app/pubspec.yaml` exists. Next step: reconstruct `app/core` and `app/routes` first (other modules import them), then models → data → controllers → views per module, verifying with `dart analyze`.
