## Descrição do Projeto

Foi desenvolvido a montagem de um circuito utilizando uma protoboard que integra um LED, um resistor dependente de luz (LDR) e um microcontrolador ESP32. O objetivo principal do projeto foi criar um sistema capaz de ajustar a intensidade do LED e captar a luminosidade  pelo LDR. A implementação foi realizada utilizando a linguagem C/C++ através da plataforma Arduino.

Durante o desenvolvimento, enfrentamos desafios significativos relacionados à interação do LDR com o ESP32 e com o programa, inicialmente obtendo leituras de intensidade luminosa iguais a zero. Com a orientação de um monitor e estudos complementares, ajustes foram feitos no código e na configuração do hardware para obter as leituras corretas.

O projeto foi concluído com sucesso, onde conseguimos mudar a intensidade do LED e captar a luminosidade do LDR.


## Autores:
 - Evandro da Silva 
 - Erlon Bié

## Código Fonte

```c
#include <Arduino.h>

int ledPin = 13;
int ledValue = 10;

int ldrPin = 36;
int ldrMax = 4000;

void setup() {
    Serial.begin(9600);
    pinMode(ledPin, OUTPUT);
    pinMode(ldrPin, INPUT);
    
    Serial.println("SmartLamp Initialized.");
}

void loop() {
    if (Serial.available() > 0) {
        String command = Serial.readStringUntil('\n');
        command.trim();
        processCommand(command);
    }
}

void processCommand(String command) {
    if (command.startsWith("SET_LED ")) {
        int value = command.substring(8).toInt();
        Serial.println("ok");
        if (value >= 0 && value <= 100) {
            ledUpdate(value);
            Serial.println("RES SET_LED 1");
        } else {
            Serial.println("RES SET_LED -1");
        }
    } else if (command == "GET_LED") {
        Serial.printf("RES GET_LED %d\n", ledValue);
    } else if (command == "GET_LDR") {
        int ldrValue = ldrGetValue();
        Serial.printf("RES GET_LDR %d\n", ldrValue);
    } else {
        Serial.println("ERR Unknown command.");
    }
}

void ledUpdate(int newValue) {
    ledValue = newValue;
    int pwmValue = map(ledValue, 0, 100, 0, 255);
    analogWrite(ledPin, pwmValue);
}

int ldrGetValue() {
    int digitalValue = analogRead(ldrPin);
    return map(digitalValue, 0, ldrMax, 0 , 100);
}