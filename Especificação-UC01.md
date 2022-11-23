
|                   |                                                UC01 - Chamar elevador                                                |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Usuário, Usuário Master, Usuário Controlador                                                                                           |
| Sumário           | Chamada de um elevador para o andar do usuário através de boteira externa.                                                                                     |
| Pré-Condições     | Nenhuma.          |
| Pós-Condições     | Elevador parado no andar onde foi chamado, aguarda entrada do usuário. |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão.                                                            |
| Ponto de Extensão | Não há nenhum Ponto de Extensão.                                                                                                                  |

***

### Fluxo Principal:
    1. Usuário, Usuário Master ou Usuário Controlador pressiona o botão de um andar na boteira externa.
    2. Elevador se movimenta com destino ao andar em que foi chamado.
    3. Elevador para no andar chamado e espera a entrada do Usuário, Usuário Master ou Usuário Controlador.
    4. Usuário, Usuário Master ou Usuário Controlador acessa o elevador.

***

### Fluxo Alternativo:
    3.1. Elevador para no andar chamado e verifica se o Usuário, Usuário Master ou Usuário Controlador é VIP por reconhecimento facial
    3.1.2. Se o Usuário, Usuário Master ou Usuário Controlador for VIP, o elevador espera a entrada do passageiro.
    3.1.3. Usuário, Usuário Master ou Usuário Controlador acessa o elevador.

***

### Fluxo de Exceção:
    3.1.2. Se o Usuário, Usuário Master ou Usuário Controlador não for VIP e o andar solicitado for de acesso VIP, o elevador não permite o deslocamento.
    
    ---
    
    4.1. Usuário, Usuário Master ou Usuário Controlador acessa o elevador.
    4.1.2. Se o limite de carga foi atingido, o elevador emite um aviso e para a operação até que a situação seja regularizada.

