## Sumário
[1. Introdução](#1introdução)  
&nbsp;&nbsp;[1.1. Propósito](#11-propósito)  
&nbsp;&nbsp;[1.2. Requisitos Funcionais](#12-requisitos-funcionais)  
&nbsp;&nbsp;[1.3. Requisitos Não Funcionais](#13-requisitos-não-funcionais)  
&nbsp;&nbsp;[1.4. Requisitos Inversos](#14-requisitos-inversos)  

# 1.Introdução

## 1.1 Propósito
<p align = "justify">O aplicativo “gasit” tem como objetivo facilitar o processo de escolha de postos para abastecer. Após abrir o app o usuário terá duas opções, cadastro (via facebook ou google+) e ingresso no app.
<p align = "justify">Devido a falta de uma plataforma que possibilite uma rápida pesquisa nos preços de gasolina em postos ao redor, várias vezes nossos usuários em potencial (motoristas), acabam abastecendo em postos cujo o preço está mais caro.

<p align = "justify">Com o aplicativo o usuário poderá selecionar a distância máxima ou mínima em km ao seu redor, para assim conseguir pesquisar os preços dos postos próximos e decidir aonde abastecerá. Existe o interesse em aprimorar várias funções do app, mas a princípio o foco será no completo funcionamento das funções básicas sem bugs.
<p align = "justify">O aplicativo “gasit” é, em resumo, um facilitador no processo para a escolha do posto no qual o usuário vai abastecer.


## 1.2 Requisitos Funcionais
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
