# Playlog

O Playlog é um pequeno programa que fiz para montar uma lista de músicas, de forma que ela fosse automáticamente organizada por ordem alfabética a cada música nova adicionada.

## Como funciona

As músicas da lista ficam salvas no arquivo de texto [log](playlist/log.txt), na pasta playlist; cada música contém informações sobre título, artista, ano de lançamento e país, além da data e horário
na qual ela foi registrada, e um número de ID de acordo com sua posição.

Ao ser iniciado, o programa abre esse arquivo, carregando as informações sobre quaisquer músicas que já estiverem lá em um vetor; em seguida, ele exibe o menu inicial, no qual o usuário
tem a opção de visualizar a lista diretamente pela própria janela do terminal, ou adicionar uma música nova, informando os dados dela para serem adicionados ao vetor.

Assim que a música é adicionada, o vetor então é automáticamente reordenado para "encaixá-la", seguindo sempre a ordem alfabética de artista, e depois de título (para o caso de várias 
músicas de um mesmo artista).

## E é isso.

Espero que gostem bastante!
