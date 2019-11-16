Nesta página, apresentaremos a estrutura de ramificação adotada para o desenvolvimento do projeto.
***

Como dito na página [sobre o projeto](https://github.com/rafaeldcampbell/miocardio-pedriatra-paciente/wiki/Sobre-o-projeto), o desenvolvimento das aplicações será feito em paralelo. Dado que as aplicações não interagem, o design de dois repositórios distintos se tornou mais apropriado. De todo modo, ambos os repositórios seguiram a mesma ramificação, logo, a estrutura apresentada aqui valerá para ambos.

A estrutura que adotamos é fortemente apoiada no **gitflow**, apesar de contar com algumas adaptações para este projeto. Aqui, será apresentado cada uma das *branches* e, em seguida, como será feita a interação entre eles.

### *Branches*
* **Master** - sendo o galho principal, contém a versão estável e validada mais recente do projeto.
* **Develop** - contém a versão mais atual e testada do desenvolvimento.
* **Release** - contém o estado mais atualizado de uma determinada versão (que estão listadas na aba de [*milestones*](https://github.com/rafaeldcampbell/miocardio-pedriatra-paciente/milestones)).
* **Feature** - cada *branch* feature é responsável por segurar todos os *commits* relacionados com o desenvolvimento de uma funcionalidade nova.

### *Interação*
1. Ao se iniciar o desenvolvimento de uma funcionalidade, é criada uma *branch* **Feature 1** a partir de **Develop**.
2. Terminado o desenvolvimento da funcionalidade, ela deve ser mesclada à *branch* **Develop** (e atualizada com a mesma *branch*).
    1. Caso se faça necessário, as correções desta funcionalidade serão executadas na mesma *branch* **Feature 1**, sempre atualizando de volta para a **Develop**.
3. Terminada a implementação de todas as *features* de uma versão, é gerada uma nova *branch* **Release 1** a partir de **Develop** com todas as funcionalidades desenvolvidas até aquela marca.
    1. As correções desta versão em especial serão feitas sempre atualizando a **Release 1** e também **Develop**.
    2. Todas as novas funcionalidades (de outras versões) serão desenvolvidas em novas *branches* **Feature** e seguiram o mesmo processo descrito anteriormente.
4. Após validada com o cliente, a **Release** será mesclada à **Master**.
    1. Caso seja necessário, todas as correções posteriores desta *release* deverão ser atualizadas não somente na **Release** correspondente, mas também na **Master** e **Develop**.

### *Controle e testes*
Para manter o controle de qualidade do código, cada *pull request* submetido é revisado pelo gerente do repositório; os *pull requests* são associados a *issues*, facilitando a revisão crítica do conteúdo submetido. Antes de se dar prosseguimento aos testes, é realizado um rápido **teste de fumaça**, executando a aplicação já com as modificações feitas.

Para cada tarefa, deve-se, também, submeter **testes de unidade** que permitam avaliar o correto funcionamento dos métodos desenvolvidos. Procura-se desenvolver ao menos um teste para cada unidade expressiva do programa, ou seja, todos os métodos excetuando os de apoio, como *getter*, *setter* e outros. Devem estar inclusos, também, alguns testes de integração que permitam verificar a correta comunicação entre os métodos.

Para cada nova submissão, todos os novos e antigos testes devem ser executados com **aprovação unânime**; caso haja alguma reprovação, o *pull request* é recusado e só será integrado à branch principal com a aprovação.


***
### Observações
1. Dado que o projeto não estará em produção até o final do desenvolvimento, o uso de branches para hotfix pareceu pouco necessário.