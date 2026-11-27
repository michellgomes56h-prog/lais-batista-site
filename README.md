# Laís Batista · Raiz Delas Studio de Beleza

Site de uma página (HTML + CSS + JS num único `index.html`, sem frameworks).

## Fotos

Coloque na pasta `img/` (mesmos nomes):

- `logo-raiz-delas.jpg` (logo horizontal, usada na abertura e no rodapé)
- `logo-flor.jpg` (flores da logo, usadas no ícone do topo)
- `lais.jpg` (retrato da Laís, de preferência em pé, proporção 4:5)
- `trabalho-01.jpg` até `trabalho-12.jpg` (fotos dos trabalhos)

Enquanto um arquivo faltar, aparece um placeholder blush com uma florzinha dourada.

## O que editar

Tudo fica no objeto `CONFIG`, no topo do `<script>`, perto do fim do `index.html`:
WhatsApp, mensagens, chave Pix, endereço, horários, links do Instagram e a lista de serviços com preços.

## Testar localmente

```bash
cd lais-batista
python3 -m http.server 8000
# abra http://localhost:8000
```

A intro roda uma vez por aba (sessionStorage). Para ver de novo, abra uma aba nova.
