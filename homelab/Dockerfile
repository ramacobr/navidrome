# Navidrome oficial com os pacotes do Alpine atualizados.
# Até a 0.65.0 o programa era recompilado para corrigir bibliotecas Go. A 0.66.0
# oficial já vem com elas em dia: volte a recompilar só se o scan acusar o binário.
FROM deluan/navidrome:0.66.0
# O pacote sqlite é só o comando de terminal: o Navidrome traz o SQLite compilado
# no binário. Removê-lo evita as CVEs desse pacote.
# As versões mínimas corrigem CVEs: o build falha se alguma não vier.
RUN apk upgrade --no-cache \
 && apk del --no-cache sqlite \
 && ! apk info -e sqlite \
 && apk info -e 'busybox>=1.37.0-r24' \
 && apk info -e 'ssl_client>=1.37.0-r24' \
 && apk info -e 'libssl3>=3.5.10-r0' \
 && apk info -e 'zlib>=1.4-r0'
