# API-calculadora-em-python
API fácil  para se calcular 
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
