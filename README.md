# GDS — Qualidade Pós-Entrega Web

Sistema online de contatos de qualidade pelo WhatsApp Web. A versão atual não possui campo de NF/etiqueta, pois o link não consegue anexar documentos automaticamente.

## Contato individual

1. Preencha AWB, destinatário, remetente e telefone.
2. Confirme as condições de contato e adicione à fila.
3. Selecione o contato e clique em **Abrir conversa com mensagem**.
4. Confira o número e o texto no WhatsApp; se necessário, anexe NF ou etiqueta diretamente na conversa.
5. Envie a mensagem no WhatsApp. Só depois clique em **Confirmar envio** no programa.

## Contatos em lote

Cole linhas de uma planilha com as colunas AWB | Destinatário | Remetente | Telefone. O programa gera a mensagem personalizada para cada registro e permite avançar para o próximo após a confirmação manual. Não faz disparos em massa automaticamente.

## Publicação

O código está neste repositório GitHub e pode ser publicado na Vercel como projeto estático. Não exige Python nem instalação local.

## Limitações e segurança

- O botão utiliza um link para abrir a conversa com o texto preenchido. O navegador e o WhatsApp do operador devem permitir essa abertura.
- O site **não anexa NF/etiqueta e não envia mensagens automaticamente**. Se necessário, o operador anexa o documento no próprio WhatsApp.
- Os registros ficam no armazenamento local do navegador, não em banco compartilhado; exporte CSV periodicamente.
- O repositório não deve receber NFs, etiquetas, listas de contatos ou dados de clientes.
- Para envio automático de documentos a partir do site, seria necessária integração aprovada com a plataforma oficial WhatsApp Business, além de controles de acesso e conformidade corporativa.
