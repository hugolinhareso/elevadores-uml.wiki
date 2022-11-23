
|                   |                                                UC04 - Interagir com o painel                                                |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Usuário, Usuário Master, Usuário Controlador                                                                                           |
| Sumário           | Interação com o botão de abrir e fechar porta dentro do elevador                                                                                     |
| Pré-Condições     | Elevado parado em um andar.          |
| Pós-Condições     | Porta aberta / Porta fechada. |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão                                                            |
| Ponto de Extensão | Não há nenhum Ponto de Extensão                                                                                                                 |

***

### Fluxo Principal:
    1. Usuário, Usuário Master ou Usuário Controlador aciona o botão de abrir porta no painel do elevador.
    2. Se o elevador estiver parado em um andar, abre a porta.

***

### Fluxo Alternativo:
    1.1. Usuário, Usuário Master ou Usuário Controlador aciona o botão de fechar porta no painel do elevador.
    2.1. Se o elevador estiver parado em um andar, fecha a porta.

***

### Fluxo de Exceção:
    2.1. Se o elevador estiver em movimento, não abre a porta.
