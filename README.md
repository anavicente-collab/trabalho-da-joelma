Nome:Ana Carolina S. Vicente, Ariadiny Soares Cano         

              ATIVIDADE DE GITHUB
1. O que é versionamento de código e qual a sua principal vantagem?
É a prática de registrar e rastrear todas as alterações feitas em arquivos de software ao longo do tempo. A principal vantagem é a segurança e o histórico de restauração, permitindo que você reverta o projeto para qualquer estado anterior caso algo dê errado. 

2. Qual é a função do comando git status dentro de um repositório?
inspecionar o estado atual do repositório. Ele exibe quais arquivos foram modificados, quais estão na área de preparação (staging area) e quais ainda não são rastreados pelo Git, ajudando você a confirmar o que será incluído no próximo commit.

3. Qual comando deve ser utilizado para transformar uma pasta comum do sistema em um repositório Git?
O comando utilizado para transformar uma pasta comum em um repositório Git é o git init. Ele cria um subdiretório oculto chamado .git no diretório de trabalho atual, que é responsável por armazenar todos os metadados e o histórico de versões do seu projeto. 

4. O que significa um arquivo estar na condição Untracked (não rastreado)?
Um arquivo Untracked (não rastreado) é um arquivo novo que existe na pasta do seu projeto, mas que o Git ainda não monitora. Isso significa que ele nunca foi adicionado ao stage e não faz parte do histórico de commits. 

5. Para que serve o comando git add . e qual a diferença em relação a git add <nome_do_arquivo>?
O comando git add . serve para preparar (colocar na staging area) todas as alterações e novos arquivos da pasta atual e seus subdiretórios. A diferença é que ele adiciona múltiplos arquivos de uma vez, enquanto git add <nome_do_arquivo> prepara apenas um arquivo específico.

6. Explique a finalidade da flag -m no comando git commit -m "mensagem".
Para deixar ainda mais claro, a flag -m significa "message" (mensagem, em inglês). Ela funciona como um atalho para você dar um nome ou uma explicação rápida para as alterações que acabou de salvar no seu código.
7. O que acontece se executarmos git commit sem informar a mensagem de confirmação?
Se você executar git commit sem a flag -m, o Git abrirá automaticamente o editor de texto padrão do seu sistema (como Vim, Nano ou Notepad) para que você escreva a mensagem de confirmação. Se o arquivo do editor for salvo e fechado vazio, ou se você tentar forçar um commit sem mensagem, o Git cancelará (abortará) o commit e nenhuma alteração será salva no histórico.


8. Qual comando é utilizado para visualizar o histórico de commits já realizados no
repositório?
O comando utilizado é o git log. Ele exibe a lista cronológica de todos os commits já realizados, mostrando detalhes como o hash identificador (SHA-1), autor, data e a mensagem do commit.

9. Para que serve o comando git remote add origin <URL>?
O comando git remote add origin <URL> serve para conectar o seu repositório local a um repositório remoto (como o GitHub ou GitLab). Ele cria um atalho chamado origin para a URL especificada, permitindo que você envie (push) e baixe (pull) códigos facilmente sem precisar digitar a URL completa todas as vezes.

10. Qual a diferença entre um repositório local e um repositório remoto no GitHub?
Um repositório local é aquele armazenado diretamente no seu computador, onde você cria e edita seus arquivos. Já o repositório remoto fica hospedado na nuvem, como no GitHub, permitindo o backup seguro do seu código e a colaboração em equipe 


11. Qual comando é utilizado para enviar as atualizações locais para o GitHub?
O comando utilizado para enviar as atualizações locais para o GitHub é o git push. Geralmente, ele é executado no terminal no formato git push origin main, onde origin representa o repositório remoto e main identifica o nome da ramificação principal. 

12. Por que é recomendável utilizar arquivos .txt ou .md em vez de arquivos .docx ao versionar
com o Git?
Arquivos .txt e .md são puramente de texto. Isso permite que o Git rastreie modificações de forma cirúrgica, possibilitando comparar linhas e palavras alteradas, realizar merges eficientes e salvar muito espaço no repositório. Por outro lado, arquivos .docx são binários zipados, o que torna o versionamento impraticável.

13. O que representa a pasta oculta .git criada na raiz do projeto?
A pasta oculta .git é o "cérebro" do controle de versão. Criada pelo comando git init, ela armazena todo o histórico de alterações, commits, branches, configurações locais e metadados do projeto. Excluí-la remove o versionamento e transforma o local em uma pasta comum.

14. Se você modificar um arquivo que já passou por um commit, qual será o status dele exibido
pelo Git?
O Git reconhece que o arquivo foi alterado em seu disco, mas essa mudança ainda não foi adicionada ao próximo commit. Ele aparecerá na cor vermelha quando você rodar o git status. 

15. O que deve ser feito antes de executar o comando git push pela primeira vez em um projeto novo?
Antes de executar o git push pela primeira vez em um novo projeto, você deve: inicializar o repositório (git init), adicionar e registrar as alterações localmente (git add e git commit), e vincular seu repositório local ao repositório remoto.
