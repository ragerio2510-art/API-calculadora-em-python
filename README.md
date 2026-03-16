# API-calculadora-em-python
API fácil  para se calcular 
API de Calculadora

Essa é uma API simples feita em Python utilizando Flask que realiza operações matemáticas básicas.
A API recebe dois números e uma operação e retorna o resultado em formato JSON.
Operações disponíveis:
soma
subtração
multiplicação
divisão
Tecnologias utilizadas
Python
Flask
Como executar o projeto
Instale o Python no seu computador.
Instale a biblioteca Flask:
Copiar código

pip install flask
Execute o arquivo da API:
Copiar código

python app.py
A API irá iniciar no seguinte endereço:
Copiar código

http://127.0.0.1:5000
Endpoint da API
POST /calcular
Esse endpoint recebe dois números e uma operação matemática.
Exemplo de requisição
Envie um POST para:
Copiar código

http://127.0.0.1:5000/calcular
Com o seguinte JSON:
JSON
Copiar código
{
 "numero1": 10,
 "numero2": 5,
 "operacao": "soma"
}
Exemplo de resposta
Se a operação for válida, a API retorna:
JSON
Copiar código
{
 "resultado": 15
}
Exemplo de erro
Se o usuário tentar dividir por zero:
JSON
Copiar código
{
 "erro": "impossivel dividir por zero"
}
Código de resposta:
Copiar código

400 Bad Request
Operações aceitas
Operação
Descrição
soma
Soma dois números
subtração
Subtrai dois números
multiplicação
Multiplica dois números
divisão
Divide dois números



from flask import Flask, request, jsonify

app = Flask(_name_)

@app.route("/calcular", methods=["POST"])
def calcular():
    
    dados = request.get_json()

    numero1 = float(dados["numero1"])
    numero2 = float(dados["numero2"])
    operacao = dados["operacao"].lower()

    resultado = None

    if operacao == "soma":
        resultado = numero1 + numero2

    elif operacao == "subtração":
        resultado = numero1 - numero2

    elif operacao == "multiplicação":
        resultado = numero1 * numero2

    elif operacao == "divisão":
        if numero2 == 0:
            return jsonify({"erro": "impossivel dividir por zero"}), 400
        resultado = numero1 / numero2


    return jsonify({"resultado": resultado})


if _name_ == "_main_":
    app.run(debug=True)



    RESPOSTAS
        o que foi feito de forma profissional:
        sendo sincero, eu fiz o codigo base mas chupei muito de videos e usei IA para conseguir arrumar pontos  e terminar o API.
        como eu posso melhorar o projeto:
        aumentar a quantidade de numeros, possibilitar usar mais operações de uma vez, e  dar mais opções de personalizacão ao usuario.
