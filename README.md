# Palacio

Sala para até 5 pessoas mostrarem a tela umas às outras direto do navegador, por WebRTC. É uma página estática: não há backend, login nem gravação.

## Usar

1. Abra o site, escolha um nome e clique em **Criar sala**.
2. Clique em **Copiar convite** e mande para os amigos. O mesmo link serve sempre.
3. Qualquer pessoa pode clicar em **Mostrar minha tela**, inclusive várias ao mesmo tempo. Para mandar som, marque a opção de compartilhar áudio na janela de captura.

Clique em uma tela para destacá-la. A sala continua mesmo se quem criou sair.

## Limites

- Cada tela sai uma vez para cada pessoa: com 5 na sala, mostrar em qualidade Boa usa até 12 Mbps de upload.
- Quem tiver o link pode entrar, e a conexão direta pode expor o IP de quem participa.
- O celular assiste, mas não mostra a tela.

## Configurar

Se alguém não conseguir se conectar por causa da rede, é preciso um servidor TURN: preencha `ICE_SERVERS` no começo do último script de `index.html`. O limite de pessoas é a constante `MAX`.
