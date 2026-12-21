Auditoria de Segurança: Ataques de Força Bruta e Medidas de Mitigação.

Sobre o projeto:

Este projeto foi desenvolvido como parte dos desafios práticos do bootcamp de Cibersegurança da Santander com a  Digital Innovation One (DIO).

O objetivo é estudar o funcionamento dos ataques de força bruta (Brute Force) e Password Spraying, entender de forma clara e objetiva como ferramentas de auditoria de segurança são utilizadas para identificar vulnerabilidades em mecanismos de autenticação e analisar medidas de prevenção e mitigação dos mesmos.

A proposta utiliza como referência um ambiente controlado de laboratório, com Kali Linux, Medusa, Metasploitable 2 e DVWA, além de outras ferramentas apresentadas anteriormente durante o bootcamp.

Ferramentas e tecnologias utilizadas e mencionadas durante o bootcamp:

    Virtual Box (Plataforma de virtualização para criação do laboratório, sem afetar o sistema operacional raiz)

    Kali Linux (Sistema operacional utilizado em atividades de auditoria de segurança)

    Medusa (Ferramenta de testes de autenticação em diferentes serviços de rede

    Metasploitable 2 (Ambiente propositalmente vulnerável para estudos de segurança)

    DVWA (Aplicação web também vulnerável para estudos e testes de segurança)

    Nmap (Ferramenta de reconhecimento e identificação de serviços e portas)
    

*Todos são importantes para aprender e praticar sobre cybersecurity, nesse caso redes de computadores.


Ambiente de laboratório proposto duante as aulas:

    A estrutura de laboratório utilizava máquinas virtuais executadas no VirtualBox.

    Kali Linux: ambiente utilizado para executar ferramentas de auditoria.

    Metasploitable 2: máquina vulnerável utilizada para estudar serviços de rede.

    DVWA: aplicação web utilizada para estudar vulnerabilidades em mecanismos de autenticação em dispositivos e servidores

(...)

Tópicos e teórias pertinentes das aulas: 

1. Ataque de força bruta (Brute Force)

É uma técnica que consiste em realizar diversas tentativas de autenticação utilizando diferentes combinações de credenciais até encontrar uma combinação válida.


2. Password Spraying

Consiste em testar uma mesma senha, geralmente comum ou previsível, em diferentes contas de usuários.


3. Wordlists

São listas de palavras, nomes de usuários ou possíveis senhas utilizadas em testes de autenticação, normalmente comuns ou usadas com maior probabilidade.

4. Enumeração

É o processo de identificação e coleta de informações sobre um sistema, seus serviços, usuários e demais recursos disponíveis.


Cenários protegio de estudo e análise proposta no bootcamp:

1. Autenticação FTP

Estudo de mecanismos de autenticação do serviço FTP e dos riscos associados a senhas fracas.

Pontos de análise:

1. Funcionamento do protocolo FTP.

2. Autenticação por usuário e senha.

3. Riscos de tentativas repetidas de autenticação.

4. A importância de utilizar protocolos seguros para transferência de arquivos em rede.


Medidas de prevenção e mitigação:

A análise dos cenários permitiu identificar diferentes medidas que podem contribuir para a segurança dos sistemas, sendo eles listados a baixo:

1. Políticas de senhas: utilizar senhas longas, únicas e resistentes a tentativas de adivinhação.

2. Autenticação multifator (MFA): adicionar uma segunda camada de autenticação.

3. Limitação de tentativas: implementar controles contra tentativas excessivas de login.

4. Monitoramento: acompanhar registros de autenticação e identificar comportamentos suspeitos.

5. Protocolos seguros: utilizar alternativas criptografadas, como SFTP ou FTPS, em vez de FTP sem criptografia, o que compromete os dados.



A atividade proposta, reforça a importância de uma abordagem que combine segurança ofensiva e defensiva, utilizando ambientes controlados para desenvolver conhecimentos técnicos e aprimorar as habilidades de capacidade de análise em segurança da informação.

