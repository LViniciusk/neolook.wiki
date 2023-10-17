Bem-vindo à wiki do Neolook. Esta wiki fornece informações detalhadas sobre o projeto Neolook e é projetada para ajudar desenvolvedores e colaboradores a entender o projeto e sua funcionalidade. Aqui você encontrará documentação, guias e informações úteis relacionadas ao projeto.

# O Sistema
Simulação é uma técnica amplamente empregada na avaliação de desempenho de sistemas de computação. Um simulador cria uma abstração do sistema alvo, capturando os aspectos mais relevantes para o estudo em questão. Neste projeto prático, o objetivo principal é analisar o desempenho relativo de diversas políticas de escalonamento voltadas para o gerenciamento de recursos em um sistema distribuído conhecido como NeoLook.

## Sistema Alvo
O sistema-alvo de estudo é o sistema NeoLook da empresa HG, uma plataforma distribuída para armazenamento e processamento de dados. O NeoLook é composto de N computadores interligados por uma rede de alta velocidade. Cada computador contém uma CPU e dois discos. Quando um programa (processo) é submetido para execução no NeoLook, o sistema primeiro seleciona em qual computador ele será executado. Assume-se que um processo executa inteiramente em um único computador. A execução de um processo em um computador, quando iniciada, consiste basicamente na realização de operações na CPU (processamento), seguida da realização de operações em um dos discos (recuperação de dados) do computador e, por fim, da transmissão de dados pela rede (que é compartilhada por todos os computadores). No que segue, faremos referência a estas operações executadas em cada recurso (CPU, disco ou rede) por processamento/operação/execução no recurso.
A execução de operações de um processo p em um recurso r (CPU, disco, ou rede)
ocorre da seguinte maneira:

• Se o recurso r está livre (não está alocado para nenhum outro processo), p assume
o recurso r, executando durante um certo intervalo de tempo Dpr . Durante este
intervalo de tempo, o recurso r é considerado alocado para p, não estando livre
para demais processos que tentem acessá-lo.

• Se o recurso r não está livre (atualmente está alocado para outro processo q), p
entra em uma fila de espera associado a r, esperando pela sua vez para executar.

• Quando p finaliza sua execução em r, p libera o recurso r, e segue tentando acessar
um dos outros recursos do sistema ou finaliza sua execução. Caso existam outros
processos à espera por r (isto é, na fila de espera de r), um destes processos é
selecionado para executar em r. Seja este processo q; a partir deste instante, q irá
executar no recurso r por um intervalo de tempo igual a Dqr . O módulo que faz a
seleção de qual processo na fila de espera de um recurso deve assumir sua execução
chama-se ESCALONADOR.