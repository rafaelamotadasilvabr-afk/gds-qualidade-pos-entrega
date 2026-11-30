# GDS — Qualidade Pós-Entrega Web V11

Sistema web para preparação de contatos no WhatsApp Web, com fila assistida e contato individual.

## Fluxo
- **Em lote:** cole AWB, destinatário, remetente e telefone; sem NF obrigatória. Abra a conversa e envie cada mensagem manualmente.
- **Contato individual sem documento:** o botão **Abrir WhatsApp sem anexo** abre o texto pronto.
- **Contato individual com NF/etiqueta:** selecione PDF, JPG ou PNG. O botão passa a **Preparar WhatsApp + documento**. Para colocar o anexo na prévia, é necessário o **auxiliar local V11**, executado no próprio computador do operador.
- O auxiliar **não clica Enviar**. Confira destinatário, PDF e legenda na janela do WhatsApp; clique Enviar e somente depois confirme no programa.

## Atualizar o auxiliar V10 para V11
Feche a janela preta atual. Dentro da pasta existente `GDS_Auxiliar_Web_v10`, substitua **somente** `app.py` pelo da correção V11. Mantenha `origem_autorizada.txt` e `.venv`. Abra `INICIAR_AUXILIAR.bat` e atualize o site com Ctrl+F5.

Verifique em `http://127.0.0.1:8765/api/ping` que `version` seja `11`, `ready` seja `true` e `originConfigured` seja `true`. Digite o endereço manualmente na barra do navegador.

## Limitações e segurança
- Sem auxiliar, um site hospedado na Vercel **não anexa arquivos automaticamente** no WhatsApp Web. Nesse caso, o arquivo deve ser anexado manualmente.
- A automação de navegador pode falhar se o WhatsApp alterar seus elementos. O auxiliar V11 tenta confirmar a prévia e retorna erro quando não consegue.
- O histórico continua somente no armazenamento local do navegador. Faça exportação CSV regularmente; não há base compartilhada ou login corporativo.
- O repositório é código-fonte, não local de armazenamento para notas fiscais ou dados dos clientes.
- Para envio sem auxiliar local, é necessária integração autorizada com a WhatsApp Business Platform e conformidade corporativa.
