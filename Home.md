Bem-vindo à wiki do Neolook. Esta wiki fornece informações detalhadas sobre o projeto Neolook e é projetada para ajudar desenvolvedores e colaboradores a entender o projeto e sua funcionalidade. Aqui você encontrará documentação, guias e informações úteis relacionadas ao projeto.

# O Sistema
Simulação é uma técnica amplamente empregada na avaliação de desempenho de sistemas de computação. Um simulador cria uma abstração do sistema-alvo, capturando os aspectos mais relevantes para o estudo em questão. Neste projeto prático, o objetivo principal é analisar o desempenho relativo de diversas políticas de escalonamento voltadas para o gerenciamento de recursos em um sistema distribuído conhecido como NeoLook.

## Sistema-alvo
O sistema alvo de estudo é o NeoLook, desenvolvido pela empresa HG, uma plataforma distribuída dedicada ao armazenamento e processamento de dados. O NeoLook é composto por um conjunto de N computadores interligados por uma rede de alta velocidade. Cada um desses computadores possui uma unidade central de processamento (CPU) e dois discos para armazenamento de dados.

Quando um programa (ou processo) é submetido para execução no NeoLook, o sistema realiza, inicialmente, a seleção do computador no qual o processo será executado. Cada processo é projetado para ser executado exclusivamente em um único computador. A execução de um processo em um desses computadores segue um fluxo típico, composto por três etapas essenciais: processamento na CPU, operações de leitura/escrita em um dos discos (recuperação de dados) e transmissão de dados pela rede. É importante observar que a rede é compartilhada por todos os computadores do sistema.

A seguir, faremos referência a essas operações executadas em cada recurso (CPU, disco ou rede) como parte do processo.