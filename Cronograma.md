| Identificador | Descrição                                                                                                                       | Prioridade | Depende de |
|---------------|---------------------------------------------------------------------------------------------------------------------------------|------------|------------|
| RF01          | O sistema deve oferecer ao usuário a opção de fazer login através do Facebook ou Google+.                                       | Alta       |            |
| RF02          | O sistema deve oferecer ao usuário a opção de visualizar a lista de postos como visitante, caso o mesmo não queira fazer login. | Alta       |            |
| RF03          | O sistema deve permitir que todos os usuários (logados ou visitantes), visualizem a lista referente aos preços de gasolina.       | Alta         | RF01, RF02 |
| RF04          | O sistema deve permitir que usuários logados sejam capazes de cadastrar um novo posto, e o preço da gasolina no mesmo.            | Alta         | RF01       |
| RF05          | O sistema deve permitir que usuários logados sejam capazes de alterar o preço da gasolina em um posto já cadastrado.                | Alta           | RF04       |
| RF06          | O sistema deve organizar a lista, por proximidade ou por menor preço. Sendo a ordem escolhida pelo usuário.                      | Média       | RF03       |
| RF07          | O sistema deve receber a localização do usuário em tempo real                                              | Alta      |            |

## 1.3 Requisitos Não Funcionais
| Identificador | Descrição                                                                                    | Depende de |
|---------------|----------------------------------------------------------------------------------------------|------------|
| RN01          | O sistema será desenvolvido através do Ionic Framework. Que utiliza Javascript, HTML e SCSS. |            |

## 1.4 Requisitos Inversos
| Identificador | Descrição                                                                                                                               | Depende de |
|---------------|-----------------------------------------------------------------------------------------------------------------------------------------|------------|
| RI01          | O sistema não deve permitir que um usuário não logado (visitante), seja capaz de cadastrar um novo posto.                               | RF04       |
| RI02          | O sistema não deve permitir que um usuário não logado (visitante), seja capaz de alterar o preço da gasolina em um posto já cadastrado.  | RF05       |
| RI03          | O sistema não deve permitir que o usuário utilize o aplicativo, caso não esteja recebendo a localização do usuário.              | RF07       |
