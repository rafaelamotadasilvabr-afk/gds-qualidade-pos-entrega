# GDS — Qualidade Pós-Entrega em Lote (Web V8)

Versão simplificada para **GitHub + Vercel**, sem Python, sem arquivos `.bat`, sem instalar auxiliares e sem reiniciar entre clientes.

## Como usar

1. Abra `index.html` para testar a interface, ou publique no Vercel.
2. Selecione **Colar lista do Excel**.
3. No Excel, organize `AWB | DESTINATÁRIO | REMETENTE | TELEFONE` e copie as linhas (com ou sem cabeçalho).
4. Cole no campo e confirme que as remessas constam como entregues e o contato é autorizado.
5. Clique em **Adicionar contatos à fila**.
6. Selecione um registro, confira a mensagem e clique em **Abrir no WhatsApp Web**.
7. Envie pelo WhatsApp e volte para clicar em **Confirmar envio**. O próximo contato pendente será selecionado automaticamente.
8. Registre confirmações, divergências e respostas na tela. Exporte o CSV para backup.

Também permite cadastrar um contato por vez. Nesse modo, você pode selecionar uma NF ou etiqueta para referência, mas precisará anexá-la manualmente na conversa do WhatsApp. **No lote, a NF não é obrigatória nem utilizada.**

## Publicar GitHub + Vercel

1. Crie ou use um repositório GitHub autorizado para o projeto.
2. Coloque `index.html`, `gds-logo.png` e `README.md` na raiz desse repositório. **Não envie dados de clientes, planilhas, NF ou etiquetas para o repositório.**
3. Na Vercel, importe o repositório em **Add New / Project**.
4. Escolha **Framework Preset = Other**, sem build command, e clique em **Deploy**.
5. A Vercel gera um link HTTPS; verifique com dados fictícios antes de usar na operação.

## Limites importantes

- A versão web **preenche uma conversa por vez**; o operador **envia manualmente** pelo WhatsApp Web e confirma o envio no programa.
- Não faz disparo automático em massa, não envia anexos automaticamente e não lê respostas automaticamente. Esses recursos dependem de integração oficial com WhatsApp Business Platform e autorização corporativa.
- Os registros ficam **somente no localStorage do navegador**. Não há banco compartilhado, login nem trilha de auditoria centralizada. Mesmo link em outro computador não mostrará os registros.
- Antes de publicar para uso com dados reais, obter aprovação da TI, privacidade e do responsável pelo número corporativo. Link público não equivale a controle de acesso.
- Use somente AWBs que constam como entregues em sistema e contatos corporativos autorizados. Preserve as evidências operacionais e a privacidade dos clientes.
- Se houver dados em versões anteriores, exporte o CSV antigo. Se a V8 substituir a V7 **no mesmo endereço do site e no mesmo navegador**, ela copia os registros da V7 na primeira abertura sem apagar os originais. Em novo domínio/computador, os dados não aparecem automaticamente; preserve uma exportação CSV da versão anterior.

Arquivos do projeto: `index.html` (tela + lógica), `gds-logo.png` (marca oficial fornecida), `README.md` (instruções).
