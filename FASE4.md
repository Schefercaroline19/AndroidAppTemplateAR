# Fase 4 — Game Over (Sanrio AR)

## Regra de derrota
A partida começa com 3 vidas. Cada contato com o obstáculo retira 1 vida. Há um intervalo mínimo de 1 segundo entre danos. Ao chegar a zero, a partida termina e a tela informa: "Suas vidas acabaram."

## Como funciona a fuga aleatória
Durante a partida, quando um personagem está carregado na cena AR, o aplicativo sorteia um intervalo entre 7 e 15 segundos. Ao chegar o momento sorteado, o personagem desaparece da cena como se tivesse se assustado e fugido, o jogador perde 1 vida e recebe um aviso. Após 1,8 segundo, o mesmo personagem reaparece para continuar a partida. A cada ciclo, um novo intervalo aleatório é sorteado. O intervalo mínimo de 1 segundo entre danos continua protegido no ViewModel.

Se não houver personagem carregado na cena (por exemplo, durante a troca ou depois de uma coleta), o evento é adiado e nenhuma vida é perdida.

## Comportamento após derrota
- O estado de partida é marcado como encerrado.
- Os botões de posicionamento, coleta e obstáculo são desativados.
- A cena AR é ocultada e o modelo é removido.
- A trilha ambiente e o tom de áudio são interrompidos.
- A Activity anterior é encerrada e a tela Game Over mostra o motivo.
- "Jogar novamente" abre uma MainActivity nova, reiniciando vidas e pontuação.

## Estado durante rotação
As vidas, a flag de encerramento e o horário do último dano ficam no SharedModelViewModel, preservado durante a recriação da tela. Uma nova partida cria um novo escopo de Activity/ViewModel.

## Roteiro de teste manual exigido
1. Iniciar: conferir 3 vidas.
2. Aguardar o evento aleatório (entre 7 e 15 segundos): o personagem deve desaparecer e o contador deve diminuir uma vida.
3. Conferir a mensagem de fuga e o reaparecimento do personagem após aproximadamente 1,8 segundo.
4. Aguardar novos eventos aleatórios até as vidas chegarem a zero.
5. Conferir que a tela Game Over aparece com o motivo da derrota.
6. Tentar coletar/posicionar após a derrota: nenhuma ação deve ocorrer.
7. Conferir que o áudio ambiente parou.
8. Tocar em "Jogar novamente": conferir nova partida com 3 vidas e pontuação zerada.

**Observação:** a fuga aleatória é um evento de jogo temporizado; não representa detecção física de colisão na câmera ou movimento animado do modelo 3D. O personagem é removido temporariamente da cena para dar o efeito de fuga e reaparece após a pausa.
