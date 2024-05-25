## Comandos utilizados no terminal para descarregar o driver padrão do esp32
```
sudo rmmod cp210x
```

## Comandos utilizados no terminal para encontrar os ids do smartlamp

```
usb-devices

lsusb
```

## Alunos Responsáveis

 - Eduardo Albuquerque [1]
 - João Rocha [2]
 - Matheus Uchoa [3]
 - Salomão Cruz [4]

## Principais Contribuições:

1. Auxiliou na documentação; 
2. Percebeu a falta do "0x" na frente dos IDs para solucionar a falha na compilação do driver;
3. Encontrou o comando para localizar os IDs; 
4. Conseguiu testar o driver, removendo o driver padrão;
