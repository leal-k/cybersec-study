# OverTheWire: Bandit

Jogo: <https://overthewire.org/wargames/bandit/> (crédito à comunidade OverTheWire).

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

> **Regra do OverTheWire:** write-ups são permitidos, **credenciais não**. As senhas ficam num gerenciador de senhas ou num arquivo fora do repositório (ex.: `~/.local/share/bandit/senhas.txt`), nunca aqui.

## Como anotar cada nível

Não copiar a solução; registrar o **raciocínio**. Formato curto:

```markdown
### Nível N → N+1
- **Pedido:** o que o enunciado quer, nas minhas palavras
- **Tentei:** o que não funcionou e por quê
- **Resolvi com:** comando(s), sem a senha
- **Aprendi:** conceito (ex.: "nome de arquivo começando com '-' é lido como opção")
```

Se travar mais de 30 min, ler só a seção *Commands you may need* e o `man` dos comandos sugeridos antes de procurar dica.

## Meta da fase 1

Níveis 0 → 15 no mínimo (até ~20 se render). Os níveis 0–12 cobrem navegação, arquivos ocultos, `find`, `grep`, `sort | uniq`, `strings`, `base64`, `tr`, `xxd` e arquivos compactados. Os seguintes entram em SSH com chave, `nc`, `openssl s_client` e `nmap`, e conectam direto com a parte de redes.

## Níveis

### Nível 0 → 1
- **Pedido:** The password for the next level is stored in a file called readme located in the home directory.
- **Tentei:** Após as boas vindas, dei um `ls` e vi um readme. Dei um `nano readme` e abri o arquivo com sucesso.
- **Resolvi com:** `ls` e `nano readme`
- **Aprendi:** `~` é a home; `nano` abre um documento no editor de texto e `cat` mostra o conteúdo do arquivo.

### Nível 1 → 2
- **Pedido:** The password for the next level is stored in a file called - located in the home directory
- **Tentei:** Tentei `ls` e vi que o arquivo chamava `-` apenas. Tentei `nano -` mas não funcionou. O - abre a leitura de entrada de dados pelo teclado. 
- **Resolvi com:** Usei o diretório no comando para conseguir abrir o documento, para evitar a leitura de dados pelo teclado. `cat ~/-` 
- **Aprendi:** Comandos com - geralmente abrem um tipo de stdin para receber dados. Quando o arquivo tem um nome problemático assim, há maneiras de contornar, por exemplo, usando o diretório.

### Nível 2 → 3
- **Pedido:** The password for the next level is stored in a file called --spaces in this filename-- located in the home directory
- **Tentei:** Tentei novamente o `cat --spaces in this filename--` e deu erro. 
- **Resolvi com:** Usei a mesma estratégia do nível anterior, usar o diretório como comando: `cat ~/--spaces\ in\ this\ filename--`, usandos barras invertidas como auxílio pra simbolizar o espaço..
- **Aprendi:** Usar barra invertida para acessar documentos com espaços.

### Nível 3 → 4
- **Pedido:** The password for the next level is stored in a hidden file in the inhere directory.
- **Tentei:** Tentei visualizar a pasta com `ls` normal e não funcionou.
- **Resolvi com:** Utilizei `ls -A` para listar os documentos escondidos. Uma vez que achei o nome do doc, um `cat` simples me mostrou a chave.
- **Aprendi:** Utilizar `-A` para listar tudo que está no diretório, mesmo escondido ele aparece.

### Nível 4 → 5
- **Pedido:** The password for the next level is stored in the only human-readable file in the inhere directory. Tip: if your terminal is messed up, try the “reset” command.
- **Tentei:** Abri o diretório `inhere` e achei 10 arquivos, todos começando com '-file0x', onde x variava de 0 a 9. Quando fui ler com `cat`, esqueci do endereço completo do diretório.
- **Resolvi com:** Utilizei `cat ~/inhere/-file0x`, lendo arquivo por arquivo, até achar um que não era um arquivo binário.
- **Aprendi:** Usar o comando file para listar o tipo de conteúdo que um arquivo contém em um diretório.

### Nível 5 → 6
- **Pedido:** The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties: human-readable; 1033 bytes in size; not executable
- **Tentei:** Li o manual. Tentei primeiro `find . -type f`; encontrei várias entradas; refinei para `find . -type f -readable -size 1033 ! -executable`. Não refinou o suficiente.
- **Resolvi com:** Por fim usei `find . -readable -type f -size 1033c ! -executable` que me devolveu um arquivo apenas.
- **Aprendi:** `find` é um comando útil que não liga para arquivos ocultos. A estrutura segue `find <onde> <teste>`. `-size X` sem unidade significa X blocos de 512 bytes. Se usar o c significa aquela quantidade de bytes. ! nega o próximo teste.

### Nível 6 → 7
- **Pedido:** The password for the next level is stored somewhere on the server and has all of the following properties: owned by user bandit7; owned by group bandit6; 33 bytes in size
- **Tentei:** Com o `ls` não encontrei nada. Tentei o `find` no servidor direto e o terminal retornou incontáveis resultados. Cancelei e comecei a filtrar por `-user`, `-group` e `-size`. O resultado retornou vários arquivos com permission denied.
- **Resolvi com:** Usei o `find /. -user bandit7 -group bandit6 -size 33c 2>/dev/null`.
- **Aprendi:** Listar `find /` em um servidor não é inteligente. Utilizar o `2>/dev/null` para jogar as mensagens com erro de permissão no lixo e ficar só com os arquivos possíveis de acessar. Os programas têm 2 canais de saída, um deles retorna o esperado e o outro retorna os erros. É possível filtrar os erros para um lixo especial, `/dev/null`, e mostrar só os resultados que não dão erro de permissão.

### Nível 7 → 8
- **Pedido:** The password for the next level is stored in the file data.txt next to the word millionth
- **Tentei:** Dei um `ls` para ver o nome do arquivo.
- **Resolvi com:** Usei `grep millionth data.txt`.
- **Aprendi:** `grep` procura a linha de texto dentro de arquivos.

### Nível 8 → 9
- **Pedido:** The password for the next level is stored in the file data.txt and is the only line of text that occurs only once
- **Tentei:** Comecei com `ls` para ver o nome do arquivo. Tentei então opções com `grep`, `sort` e `uniq`, usando o valor `-u` depois do `uniq`.
- **Resolvi com:** Usei `sort data.txt | uniq -u`.
- **Aprendi:** O `grep` só funciona se você tiver os parâmetros para busca, no caso, a opção e o arquivo. Sem isso ele falha. Como o desafio não falou nada que estava perto, nem uma palavra que poderia ser reconhecida, o `grep` não fazia sentido aqui. Apenas o `sort` pode ser usado para filtrar e posteriormente usar o `uniq` para fazer a filtragem de duplicatas ou coisas únicas. O `-u` é exatamente para pegar a única ocorrência.

### Nível 9 → 10
- **Pedido:** The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters.
- **Tentei:** Comecei com `ls` para ver o nome do arquivo. Tentei usar `grep == data.txt | strings` mas o resultado do `grep` era `binary file matches`. 
- **Resolvi com:** Troquei e usei `strings data.txt | grep ===`.
- **Aprendi:** A ordem dos comandos importa. Quem abre o arquivo tem que vir primeiro, e a filtragem é depois. O strings é usado para transformar, nesse caso, dados binários em texto. 

### Nível 10 → 11
- **Pedido:** The password for the next level is stored in the file data.txt, which contains base64 encoded data
- **Tentei:** Comecei com `ls` para ver o nome do arquivo.
- **Resolvi com:** Usei `base64 -d data.txt`.
- **Aprendi:** `base64` é um comando para encodar ou decodar base64.

### Nível 11 → 12
- **Pedido:** The password for the next level is stored in the file data.txt, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions
- **Tentei:** Comecei com `ls` para ver o nome do arquivo. Usei cat data.txt para ver o texto cifrado. Depois tentei pegar a senha cifrada e usar echo TEBbmJCB8DlA0zTewHxVQ0JPLxMvDkeA | tr 'a-z' 'A-Z' 13, mas não deu certo. Depois tentei cat data.txt | tr 'ab' 'no' mas também não deu certo. Então tentei cat data.txt | tr 'a-zA-Z' 'n-mN-M', mas o tr não dá a volta completa no alfabeto, sendo necessário ir até a letra Z e depois do A até o final. 
- **Resolvi com:** Usei cat data.txt | tr 'a-zA-Z' 'n-za-mN-ZA-M'.
- **Aprendi:** tr é um comando para traduzir textos em outros, utilizando de parâmetros que você mesmo define. No meu caso eu precisava dar uma volta no alfabeto, já que A -> N, e N -> A. Assim, tinha que percorrer do N até o Z, e do A até o M, para completar a volta no alfabeto. As listas criadas são independentes, então ele substitui um caractere pelo da outra, e o que não estiver na lista, fica igual, como números, espaço e pontuação.

### Nível 12 → 13
- **Pedido:** The password for the next level is stored in the file data.txt, which is a hexdump of a file that has been repeatedly compressed. For this level it may be useful to create a directory under /tmp in which you can work. Use mkdir with a hard to guess directory name. Or better, use the command “mktemp -d”. Then copy the datafile using cp, and rename it using mv
- **Tentei:** `gzip -d > arquivo`: o `gzip -d` descomprime no lugar e não escreve na saída; o `>` só criava arquivos vazios. `gzip -d` sem a extensão `.gz` dá "unknown suffix". Renomeei uma camada já descomprimida e tentei descomprimir de novo com o formato errado. Ou seja, tinha que rodar `file` depois de cada passo e não confiar no nome do arquivo.
- **Resolvi com:** Usei uma pasta temporária `mktemp -d`, reverter o hexdump com `xxr -r` e repetir o ciclo:
 ```
  file X  ->  renomear com a extensão do formato real  ->  descomprimir  ->  ls
  ```
  até o `file` responder `ASCII text`.
- **Aprendi:** Hexdump é uma representação em texto de bytes. `xxd -r` reverte isso. `gzip` e `bzip2` comprimem e trocam o arquivo de lugar, o `tar` só empacota e não apaga o original, também extrai os arquivos com o nome que foi guardado neles. Também, o `gzip` tem metadados que contam a história do arquivo, o nome original dele. Nesse caso, um dos exemplos foi quando ele contou `(was data2.bin)`.

### Nível 13 → 14
- **Pedido:** The password for the next level is stored in /etc/bandit_pass/bandit14 and can only be read by user bandit14. For this level, you don’t get the next password, but you get a private SSH key that can be used to log into the next level. Look at the commands that logged you into previous bandit levels, and find out how to use the key for this level.
- **Tentei:** Rodei o `scp` dentro do servidor do Bandit (prompt `bandit13@bandit`), ele tentou copiar o arquivo para ele mesmo (`127.0.0.1`). O `scp` roda na máquina que recebe o arquivo. Na primeira conexão com a chave, o SSH recusou por permissões abertas demais ("UNPROTECTED PRIVATE KEY FILE").
- **Resolvi com:**
  ```bash
  # no Fedora
  scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private ~/.local/share/bandit/
  chmod 600 ~/.local/share/bandit/sshkey.private
  ssh -i ~/.local/share/bandit/sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
  # já como bandit14
  cat /etc/bandit_pass/bandit14
  ```
  Assim consegui acessar a senha.
- **Aprendi:** Como funciona autenticação por chave: a pública fica no servidor (`~/.ssh/authorized_keys`), a privada fica com o cliente; o cliente assina um desafio e a privada nunca viaja pela rede. O SSH recusa chave privada legível por outros: `chmod 600`, permitindo que só o dono leia e escreva. `scp` copia arquivos por SSH; a porta é `-P` maiúsculo, diferente do `ssh` que é `-p` minúsculo.

### Nível 14 → 15
- **Pedido:** The password for the next level can be retrieved by submitting the password of the current level to port 30000 on localhost.
- **Tentei:** Entrei com o usuário do level anterior.  
- **Resolvi com:** Usei `nc 127.0.0.1 30000`. Em seguida colei a senha do level anterior.
- **Aprendi:** `nc` abre uma conexão TCP crua, sem nenhum protocolo ouvindo por cima. Então consigo conversar diretamente com o programa naquela porta.

### Nível 15 → 16
- **Pedido:** The password for the next level can be retrieved by submitting the password of the current level to port 30001 on localhost using SSL/TLS encryption
- **Tentei:** Procurei "TLS" no `man openssl` e no `openssl -help` e não achei nada. O `openssl` funciona com subcomandos, cada um com a própria ajuda. O `openssl help` lista os subcomandos, e o cliente TLS é o `s_client`. `openssl s_client -help | grep connect` não filtrava nada, porque a ajuda sai no stderr, "cano 2" da saída dos programas, e o pipe só leva o stdout "cano 1". Resolvi com `2>&1`, que junta o stderr ao stdout antes do pipe. Primeira tentativa: `openssl 127.0.0.1:30001 <senha>`. Esqueci do subcomando `s_client` e a opção `-connect`, e a senha foi como argumento, que o `s_client` não envia ao servidor. A senha tem que ser enviada depois que a conexão abre, como no nível anterior.
- **Resolvi com:** Usei openssl s_client -connect 127.0.0.1:30001. Após a enxurrada do terminal digitei a senha do level e adquiri a nova.
- **Aprendi:** Senha como argumento fica no histórico do shell e aparece no `ps` para outros usuários. TLS é uma camada entre o TCP e a aplicação, que antes de qualquer dado, tem um handshake em que o servidor apresenta um certificado e os dois combinam chaves; depois, tudo viaja criptografado. Por isso o `nc` não funciona aqui, porque ele mandaria texto cru para quem espera um handshake. `openssl s_client -connect host:porta` é o "`nc` com TLS, ele faz o handshake e depois liga o teclado na conexão. Ferramentas com subcomandos (`openssl`, `git`) têm ajuda por subcomando: `openssl help` lista e `openssl <sub> -help` detalha.

### Nível 16 → 17
- **Pedido:** The credentials for the next level can be retrieved by submitting the password of the current level to a port on localhost in the range 31000 to 32000. First find out which of these ports have a server listening on them. Then find out which of those speak SSL/TLS and which don’t. There is only 1 server that will give the next credentials, the others will simply send back to you whatever you send to it.
- **Tentei:** Varri o intervalo com `nmap -p 31000-32000 localhost` e encontrei 5 portas abertas. Ao rodar o `-sV` nelas, separei a lista com espaço. O shell quebrou em vários argumentos, o `-p` ficou só com a primeira porta e o `nmap` tentou resolver as outras como nomes de máquinas. A lista tem que ser um argumento só: `-p 31xxx,31xxx,...`. Tentei o `openssl s_client` na porta que o `nmap` identificou como `echo` sem TLS. Deu erro de `unexpected message`, o serviço devolveu o meu próprio ClientHello. Na porta certa, colei a senha e o `s_client` só respondeu `KEYUPDATE`: a senha começa com `k`, e no modo interativo o `s_client` trata `Q`, `R`, `k` e `K` no início da linha como comandos. Resolvi com `-quiet` que desliga esses comandos.
- **Resolvi com:** Usei openssl s_client -connect 127.0.0.1:31790 -quiet, colei a chave do desafio, copiei a chave SSH nova, criei um documento, colei ela e mudei as permissões.
- **Aprendi:** Varredura de portas com `nmap`: `-p` escolhe as portas, intervalo `a-b` ou lista `a,b,c` sem espaços; `-sV` conversa com cada porta para identificar o serviço, e é lento, por isso é bom rodar só nas portas abertas. Depois afunilar as abertas que falam TLS, com `ssl` na coluna SERVICE, é a que responde diferente. `openssl s_client` interativo interpreta letras no início da linha como comandos, e `-quiet` anula isso. Quando tiver uma chave privada em arquivo: copiar do `BEGIN` ao `END`, terminar com quebra de linha, `chmod 600`, `ssh -i`. Depois de entrar, ler a senha em `/etc/bandit_pass/` para não depender mais da chave.

### Nível 17 → 18
- **Pedido:** There are 2 files in the homedirectory: passwords.old and passwords.new. The password for the next level is in passwords.new and is the only line that has been changed between passwords.old and passwords.new
- **Tentei:**   
- **Resolvi com:** Usei `diff passwords.old passwords.new`. O resultado da new me deu a chave.
- **Aprendi:** `  ` é o comando pra ver a diferença entre 2 arquivos.

### Nível 18 → 19
- **Pedido:** The password for the next level is stored in a file readme in the homedirectory. Unfortunately, someone has modified .bashrc to log you out when you log in with SSH.
- **Tentei:** Usei primeiro `ssh bandit18@bandit.labs.overthewire.org -p 2220 cat ~/readme`, mas tive uma mensagem de erro. O comando com ~ normal me retorna a busca no meu próprio ambiente, o meu shell expandiu o ~ para o meu home. 
- **Resolvi com:** Usei `ssh bandit18@bandit.labs.overthewire.org -p 2220 'cat ~/readme'`.
- **Aprendi:** O ssh aceita um comando depois do destino de conexão, rodando esse comando ao invés de abrir um shell interativo no servidor, mostra a saída e desconecta. Ao usar aspas simples nos comandos começando com ~, o shell não expande e o comando passa adiante pro servidor.

### Nível 19 → 20
- **Pedido:** To gain access to the next level, you should use the setuid binary in the homedirectory. Execute it without arguments to find out how to use it. The password for this level can be found in the usual place (/etc/bandit_pass), after you have used the setuid binary.
- **Tentei:** Usei o ls -l pra conseguir ler os metadados e verificar que o s do setuid estava realmente no usuário. Depois rodei o ./bandit20-do e entendi como usava, com a explicação que se abriu. Usei ./bandit20-do whoami e ./bandit20-do id para poder entender como o setuid funcionava.
- **Resolvi com:** Usei ./bandit20-do cat /etc/bandit_pass/bandit20 para acessar a senha.
- **Aprendi:** O setuid me dá a permissão de usar o arquivo binário como intermediário, não precisando ser necessariamente o bandit20. o uid é o usuário real, e o euid é o usuário com quais as permissões o processo age. Por causa do setuid, o comando roda como bandit20, mesmo eu sendo o 19. 

### Nível 20 → 21
- **Pedido:** There is a setuid binary in the homedirectory that does the following: it makes a connection to localhost on the port you specify as a commandline argument. It then reads a line of text from the connection and compares it to the password in the previous level (bandit20). If the password is correct, it will transmit the password for the next level (bandit21).
- **Tentei:** Usei `nc -p localhost 51234`, mas ele não escutava nada, porque sem o `-l` o `nc` é cliente, e no netcat o `-p` define a porta de origem de uma conexão.
- **Resolvi com:** Usei `nc -l 51234` no primeiro terminal, e no segundo terminal usei `./suconnect 51234`. Abri 2 terminais porque era mais fácil para fazer a conversa na rede.
- **Aprendi:** O `nc` faz os 2 papeis, de escutar e conectar. com `-l` ele ouve, e sem a opção ele conecta. O servidor de conexão precisa estar escutando antes de alguém tentar conectar. Reverse shell utiliza esse método, deixar uma porta aberta e algum alvo conectar em mim.

### Nível 21 → 22
- **Pedido:** A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.
- **Tentei:** Olhei primeiro na pasta que ele manda no enunciado. Achei um script do `bandit22`. Dei um `cat` nele e vi um diretório raiz de onde o `.sh` é executado. Fui até ele e dei um `cat` no `.sh`. Vi que ele joga a senha num arquivo na pasta `tmp` para todos poderem ter acesso, usando `chmod`.
- **Resolvi com:** Usei `cat /tmp/>nome_da_pasta<` e consegui pegar a senha.
- **Aprendi:** O `cron` executa comandos em horários e datas definidos, e seguir a trilha do `cron` me leva aos scripts, o que eles fazem e onde deixam o resultado. 

### Nível 22 → 23
- **Pedido:** A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.
NOTE: Looking at shell scripts written by other people is a very useful skill. The script for this level is intentionally made easy to read. If you are having problems understanding what it does, try executing it to see the debug information it prints.
- **Tentei:** Refiz os mesmos passos do nível 21.
- **Resolvi com:** Quando cheguei no `.sh` executado, era um simples algoritmo em bash pra calcular o nome da pasta depois do `tmp`. Executei a hash e consegui o nome da pasta, e depois acessei da mesma maneira que o nível anterior, com um `cat` no `/tmp/>nome_da_pasta<`.
- **Aprendi:** Um nome secreto de arquivo feito a partir de informações públicas não é segredo nenhum, assim, qualquer um que lê o script sabe reproduzir os passos.

### Nível 23 → 24
- **Pedido:** A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.
NOTE: This level requires you to create your own first shell-script. This is a very big step and you should be proud of yourself when you beat this level!
NOTE 2: Keep in mind that your shell script is removed once executed, so you may want to keep a copy around…
- **Tentei:** Reaproveitei os passos anteriores, mas quando cheguei a ler o `.sh` me dava apenas um script de algo que ocorria. O script roda como `bandit24`, que acessa a senha, mas eu sou o `bandit23` por enquanto. Então com o script rodando comoo `bandit24`, preciso de um jeito de pegar essa senha e colocar em um lugar que eu consiga ler.
- **Resolvi com:** Criei uma pasta temporária que só eu tinha acesso com `mktemp -d`. Peguei essa pasta e usei `chmod 777`. Criei então um script de pegar a senha, usando `cat` e mandando para um arquivo que seria criado quando o script rodasse. Dei permissão `chmod +x` para o script que escrevi. Copiei então o script para a pasta que roda ele: `cp /tmp/tmp.oXApeDsQiQ/pegaSenha.sh /var/spool/bandit24/foo`. Depois disso foi uma questão de esperar e usar o `ls -A` para verificar se o `.txt` que mandei criar aparecia. Uma vez que apareceu, li ele com `cat` e peguei a senha para o próximo nível.
- **Aprendi:** O `cron` remove o script uma vez que ele roda, `rm -rf`, então se ele sumir é um sinal de que rodou o script. O script também precisa ser executável e ser do dono certo, senão o timeout do `cron` não roda ele. Também, uma pasta onde um usuário menos privilegiado consegue escrever scripts que um usuário mais privilegiado pode rodar scripts é um caminho fácil de escalação de privilégio.