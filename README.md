# Bravelo

Official Google Antigravity plugin for **Bravelo ERP** — connect your Brazilian marketplace seller account (Mercado Livre, Shopee, TikTok Shop, SHEIN, and NF-e) to consult orders, catalog, inventory, promotions, store health, fiscal readiness, and business profitability directly inside Antigravity.

> **For reviewers:** Remote Streamable HTTP MCP server at `https://api.bravelo.com.br/mcp` using public OAuth 2.1 with PKCE `S256` (`clientId: "bravelo-antigravity"`). Local surfaces (`https://antigravity.google/oauth-callback`) are verified end-to-end; Remote Agents (`https://antigravity.google.com/oauth/callback`) has its callback registered and isolated on the authorization server, with live end-to-end validation pending Marketplace listing.

---

## Como funciona (para vendedores)

Conecte sua conta do **Bravelo ERP** ao Antigravity sem precisar copiar senhas ou chaves de API:

1. Instale o plugin e inicie a autorização com sua conta Bravelo no navegador.
2. Confira (ou selecione) a empresa desejada e clique em **Autorizar acesso**.
3. Na página de retorno, copie o código exibido (válido por **2 minutos**) e cole em **Enter authorization code → Submit** no Antigravity.

> **Não abriu o navegador automaticamente?** No App, abra **Plugins** (ou **Customizations**) → **Installed** → **MCP Servers** e clique em **Authenticate** no servidor do plugin (`bravelo_erp`).
>
> **Já tinha configurado o `bravelo` manualmente em `~/.gemini/config/mcp_config.json`?** Remova ou desabilite (`"disabled": true`) a entrada manual antiga antes de autenticar o plugin. Como ambos usam a mesma conta/aplicativo, manter os dois ativos duplica as ferramentas e faz o último login derrubar o anterior.

## Permissões e segurança

- O acesso respeita o usuário, a empresa e os escopos aprovados na tela de consentimento OAuth 2.1.
- Alterações críticas e confirmações de escrita seguem as regras de proteção configuradas no ERP (**Configurações → Agentes de IA**).
- Você pode revogar ou desconectar o acesso a qualquer momento dentro do Bravelo em **Configurações → Agentes de IA**.

## Links e suporte

- Site oficial: [www.bravelo.com.br](https://www.bravelo.com.br)
- Política de Privacidade: [www.bravelo.com.br/privacidade](https://www.bravelo.com.br/privacidade)
- Termos de Uso: [www.bravelo.com.br/termos](https://www.bravelo.com.br/termos)
- Suporte: [suporte@bravelo.com.br](mailto:suporte@bravelo.com.br)
- Privacidade / DPO: [dpo@bravelo.com.br](mailto:dpo@bravelo.com.br)
