# Camera ao vivo e gravacao de audio

Uma pagina HTML pura com camera ao vivo e gravacao de audio.

## Requisitos

- Navegador com suporte a getUserMedia e MediaRecorder.
- Servir em HTTPS ou localhost para liberar camera e microfone.

## Como usar

1. Abra o index.html via um servidor local.
2. Clique em "Iniciar camera" e permita o acesso.
3. Clique em "Gravar audio" para iniciar a gravacao.
4. Clique novamente para parar; o audio vai reproduzir ate o fim.
5. Ao terminar a reproducao, o botao vira "Gravar de novo".

## Observacoes

- Se a reproducao nao iniciar automaticamente, clique no player.
- O audio gravado fica apenas na memoria da pagina.
