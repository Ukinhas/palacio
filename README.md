# Palacio

Transmita sua tela para os amigos direto do navegador, por WebRTC. É uma página estática: não há backend, login nem gravação.

## Usar

1. Abra o site no Chrome ou Edge do computador e clique em **Transmitir minha tela**.
2. Na janela de captura, marque a opção de compartilhar áudio se quiser som.
3. Copie o link e mande para os amigos. Eles só precisam abrir, inclusive no celular.

Mantenha a aba aberta enquanto transmite. Cada transmissão gera um link novo.

## Limites

- O vídeo sai uma vez para cada pessoa, então o upload necessário é a qualidade escolhida vezes o número de espectadores. Funciona bem com até cerca de 5.
- Quem tiver o link assiste, e a conexão direta pode expor o IP de quem participa.
- O celular assiste, mas não transmite.

## Configurar

Para usar seu próprio servidor TURN, preencha `ICE_SERVERS` no começo do script em `index.html`. Vazio, a página usa os servidores públicos do PeerJS.
