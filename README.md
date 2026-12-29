# Meu Financeiro: PWA para GitHub Pages

## Publicação
1. Crie um repositório **público** no GitHub, por exemplo `meu-financeiro`.
2. Envie somente os arquivos desta pasta/ZIP para a raiz do repositório: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`.
3. Em **Settings → Pages → Build and deployment**, escolha **Deploy from a branch**, branch **main**, pasta **/(root)** e **Save**.
4. Aguarde a publicação. O endereço será apresentado pelo próprio GitHub Pages.
5. Abra o endereço HTTPS no celular e use a opção de instalar/adicionar à tela inicial.

## Privacidade
**NUNCA** publique `meus_dados_financeiros_PRIVADO.json` nem sua planilha no GitHub. O site público inicia vazio. Abra a aba **Dados e backup** e importe o JSON privado apenas no seu celular. Os dados ficam no `localStorage` desse navegador. Não há login, criptografia de dados em repouso, sincronização entre dispositivos ou envio a banco. Limpar os dados do navegador pode apagar registros: exporte backups.

## Regras de negócio
- A situação de pagamento é registrada por valor e data. Pagamento parcial continua pendente.
- Alertas de vencimento são exibidos quando o aplicativo é aberto; não são notificações push em segundo plano.
- A rentabilidade dos investimentos é `valor atual - valor aplicado`, sem impostos, taxas ou ajuste temporal.
- Totais históricos da planilha são mantidos como referência; não são recalculados a partir das edições de contas.
