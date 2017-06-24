# SGPA-CONSUMER-API

![N|Solid](https://uploaddeimagens.com.br/images/000/962/420/original/Screenshot_from_2017-06-23_19-52-50.png?1498258385)

Trata-se de uma api para consumir dados da base de dados Solinftec. 
### Tabelas integradas
  - DDN_DETALHES_OPERACAO
  - DDN_METEOROLOGIA
  - DDN_PLUVIOMETRO

### Exemplificando
#
##### 1ª ETAPA.VALIDANDO O PRIMEIRO TOKEN
> Requisição [POST] /v1/auth/token
```json
{
    "username":"alan",
    "password":"turing"
}
```
> Resposta
```json
{
    "token":"eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0aGlhZd28udGFoYXJhIiwiYXVkaWVuY2UiOiJ3ZWIiLCJjcmVhdGVkIjoxNDk4MjU3MjI4NDk4LCJ1bmlkYWRlIjpudWxsLCJleHAiOjE0OTgyNTc4Mjh9.tyTCuzJY_PDAhm-86jvNHTl2wWBDED327IzDCtuAQ2eeKQluhSf5gHQZFFeqvk9qkmdjEv9XTXrTbWzvtjv9Xg"
}
```
#
##### 2ª ETAPA. BUSCANDO REGISTROS
Agora com um token valido, já podemos realizar uma busca pelos registros.
> Requisição [POST] /v1/busca-registro
```json
{
    "tabela":"DDN_METEOROLOGIA",
    "data":[2017,5,19]
}
```
Note que não foi informado os campos, dessa maneira teremos como resposta todos os campos integrados, caso contrario, deverá ser informado os campos desejados atravez do atributo (campo).
> Resposta
```json
{
    "tabela":"DDN_METEOROLOGIA",
    "data":[2017,5,19]
}
```
#
## Diagrama
![N|Solid](http://i.imgur.com/mRdTJec.png)



