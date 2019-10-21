Nesta seção, apresentamos um padrão para submissão de *pull request*. Vale ressaltar que a leitura e compreensão da [estrutura de ramificação](https://github.com/rafaeldcampbell/miocardio-pedriatra-paciente/wiki/Ramifica%C3%A7%C3%A3o), apresentada anteriormente, é essencial.
***
### *Fork* e *clone*
O primeiro passo é fazer um *fork* do repositório principal para seu repositório pessoal. Para isso, basta ir à pagina inicial do [repositório](https://github.com/rafaeldcampbell/miocardio-pedriatra-paciente) e clicar no botão ***Fork***, que fica no topo direito da tela. Após aguardar o processo, basta clonar o repositório para sua máquina e configurar suas credenciais normalmente.

### Abrindo *branch*
Ao selecionar a *issue* que deseja resolver, o primeiro passo é criar uma *branch* para o desenvolvimento desta *feature*.

Supondo que queremos resolver a ***issue 2*** do projeto. Primeiro iremos para a *branch* **develop** e, de lá, criaremos nossa *branch*. Para isso, basta executar o comando `git checkout develop` e, em seguida,  `git checkout -b issue2`; depois, atualizamos a origem com `git push origin issue2`.

Feito isso, ao abrir sua cópia do repositório no **GitHub**, uma mensagem com o botão **Compare & Pull Request** deve aparecer; ao clicar no botão, abrirá uma tela para que você adicione as informações de seu *pull request*. Primeiro, configuramos as informações das referências: 
* ***Base fork*** - é a base de onde você criou seu fork. No geral, será **rafaeldcampbell/miocardio-pedriatra-paciente**.
* ***Base*** - é a *branch* para onde você pretende enviar seu *pull request*; selecione **develop**.
* ***Head fork*** - é o seu repositório, sua cópia do repositório original.
* ***Compare*** - é a *branch* que você alterou; nesse caso, será a **develop**.

Feito isso, basta adicionar um **título** e uma **mensagem** (essa é opicional); por fim, basta clicar em 
***Create pull request***.

### Desenvolvendo
Neste ponto, sua *branch* já está criada e atualizada com todos os repositórios. Agora, o próximo passo é fazer o desenvolvimento e gerar quantos *commits* se deseje. Depois de todas as alterações feitas e da *feature* estar devidamente testada, será a hora de subir a versão final para o repositório principal.

Depois de se atualizar com a origem (use `git fetch`), deve-se realizar a mescla das informações de **develop** para dentro de sua branch; uma solução é usar `git merge origin/develop`, outra é usar `git rebase origin/develop`. Resolva os conflitos, se necessário, e então atualize **develop** com suas informações. Para isso, basta seguir:
```
git checkout develop
git pull --rebase
git merge issue2 --no-ff (*)
```
**(*)** O uso da tag ***--no-ff*** é facultativo, implica apenas na organização dos ramos no gráfico.
 
Por último, siga os mesmos passos para a geração do *pull request*.