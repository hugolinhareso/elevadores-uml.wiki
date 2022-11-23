
|                   |                                                UC03 - Acionar emergência                                                |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Usuário, Usuário Master, Usuário Controlador                                                                                           |
| Sumário           | Acionamento do botão de emergência do elevador                                                                                     |
| Pré-Condições     | Nenhuma.          |
| Pós-Condições     | Elevador para no próximo andar e abre as portas. |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão                                                            |
| Ponto de Extensão | Não há nenhum Ponto de Extensão                                                                                                                 |

***

### Fluxo Principal:
    1. Usuário ou Usuário Master aciona o botão de emergência do elevador.
    2. Elevador para no próximo andar.
    3. Elevador abre as portas para o usuário ou usuário master sair.

***

### Fluxo Alternativo:
    2.1 Elevador não para no próximo andar.
    2.1.2 Usuário ou usuário Master desce no andar em que o elevador parar.
    3.1 Elevador não abre as portas.
    3.1.2 Usuário ou Usuário Master abre manualmente.

***

### Fluxo de Exceção:
    2.1 Elevador fica parado.
    2.1.2 Usuário ou Usuário Master tem que ficar esperando por ajuda para poder sair do elevador.
