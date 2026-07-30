# oauth-callback

Página estática de redirecionamento para fluxos OAuth de desenvolvimento local.

Existe porque o Mercado Livre (entre outros provedores) recusa `localhost` como URI de redirect e exige um endereço HTTPS público. Esta página serve como destino: recebe o `?code=...`, exibe o valor e oferece um botão de copiar.

Publicada em: https://miguelplaza17.github.io/oauth-callback/

## Como funciona

Todo o processamento é feito no navegador com `URLSearchParams`. O código de autorização é lido da barra de endereços e renderizado na tela — não há backend, requisição de rede ou armazenamento. A página é servida pelo GitHub Pages como HTML estático.

O código exibido é de uso único e expira em poucos minutos. A troca por access token acontece no seu terminal, usando o client secret, que nunca passa por aqui.

Usado por [mercadolivre-mcp](https://github.com/miguelplaza17/mercadolivre-mcp).
