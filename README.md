# Nick Festas — prévia

Prévia comercial independente produzida por Bruno Luque, com fotografias e informações do perfil oficial [@nickfestastubarao](https://www.instagram.com/nickfestastubarao/), consultado em 24/11/2026. Não é o site oficial da Nick Festas e não representa aprovação ou contratação pela empresa.

## Executar

Site estático, sem dependências nem etapa de build. Sirva esta pasta com qualquer servidor estático (por exemplo `python -m http.server`) e abra `index.html`. Publicação: GitHub Pages a partir da branch `main`, pasta raiz.

## Organização

- `index.html`: conteúdo semântico, navegação, cenários, formulário e rodapé.
- `assets/css/style.css`: tokens, fontes locais, palco, seções e fallback sem animação.
- `assets/js/main.js`: menu, mensagens do WhatsApp, troca de cenário por rolagem, revelações e formulário.
- `assets/img`: fotos WebP derivadas das fotos enviadas pela Nick Festas em 10/12/2026 (`preparar-imagens-cliente.py`; rosto real no boneco de papelão desfocado), logo rosa fornecida por Bruno em 24/11/2026 e marca BL original.
- `assets/fonts`: Bodoni Moda, Manrope e Pinyon Script (licença OFL), auto-hospedadas.

## Experiência

A troca de cenário é uma seção sticky dirigida pela rolagem nativa: balões sobem e revelam o próximo cenário real. É reversível e não captura a roda do mouse nem o toque. Com `prefers-reduced-motion` ou sem JavaScript, a mesma seção vira uma lista de cenários com legenda.

O formulário só prepara uma mensagem para o WhatsApp da bio, (48) 99158-5879. Não envia nada sozinho, não reserva data e não armazena dados.

## Fontes e limites

Fotos: enviadas pela Nick Festas em 10/12/2026 (até a versão 0.1.1, a prévia usava fotos do perfil do Instagram). Duas fotos de lembrancinhas trazem crédito de Ana Bona Fotografia. Nada foi gerado por IA. Textos: bio e legendas do perfil. Sem preços, pacotes, depoimentos, capacidade ou endereço, que ainda não foram confirmados.

Antes de uma versão oficial: autorização de uso das fotos e créditos dos fotógrafos, fotos de casamentos, formaturas, chá de bebê e dos doces, e validação dos textos pela Nick Festas. O monograma BL identifica esta prévia; a versão final segue o acordo de autoria.
