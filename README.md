import serial
import datetime
import time
import csv
from tabulate import tabulate

# --- CONFIGURAÇÕES ---
PORTA_SERIAL = 'COM5' # Ajuste para a sua porta COM
VELOCIDADE_SERIAL = 115200
# -------------------

timestamp = datetime.datetime.now().strftime("%Y-%m-%d_%H-%M-%S")
nome_arquivo = f'leituras_sensor_{timestamp}.csv'

cabecalhos = [
    'Timestamp', 'Numero_Medida_Rajada', 
    'F1_415nm', 'F2_445nm', 'F3_480nm', 'F4_515nm', 
    'F5_555nm', 'F6_590nm', 'F7_630nm', 'F8_680nm'
]

# Abre o arquivo para escrever o cabeçalho
with open(nome_arquivo, 'w', newline='') as f:
    # --- ALTERAÇÃO 1 ---
    # Adicionamos o 'delimiter' para usar ponto e vírgula
    writer = csv.writer(f, delimiter=';')
    writer.writerow(cabecalhos)
print(f"Arquivo de log criado: {nome_arquivo}")

try:
    print(f"Abrindo a porta serial {PORTA_SERIAL}...")
    with serial.Serial(PORTA_SERIAL, VELOCIDADE_SERIAL, timeout=2) as arduino:
        print("Aguardando sinal inicial do Arduino...")
        while True:
            if "ARDUINO_PRONTO" in arduino.readline().decode('utf-8'):
                print("Arduino conectado e pronto.")
                break
        
        while True:
            user_input = input("\n>>> Pressione Enter para iniciar uma nova rajada (ou digite 's' e Enter para sair): ")
            if user_input.lower() == 's':
                break
            
            arduino.reset_input_buffer()
            print("Enviando comando para o Arduino...")
            arduino.write(b'm\n')
            
            while True:
                if "PRONTO" in arduino.readline().decode('utf-8'):
                    print("Confirmação recebida. Coletando dados...")
                    break
            
            dados_da_rajada = []
            
            while True:
                linha = arduino.readline().decode('utf-8').strip()
                
                if linha.startswith("DADO,"):
                    dados = linha.split(',')[1:]
                    timestamp_medida = datetime.datetime.now().strftime("%H:%M:%S.%f")[:-3]
                    dados_da_rajada.append([timestamp_medida] + dados)
                    print(f"Medida {dados[0]} recebida.")
                
                elif "FIM_DA_RAJADA" in linha:
                    break
            
            if dados_da_rajada:
                print("\n" + "="*20 + " RESULTADO DA RAJADA " + "="*20)
                tabela = tabulate(dados_da_rajada, headers=cabecalhos, tablefmt="grid")
                print(tabela)
                
                # Abre o arquivo para anexar os dados da rajada
                with open(nome_arquivo, 'a', newline='') as f:
                    # --- ALTERAÇÃO 2 ---
                    # Adicionamos o 'delimiter' aqui também
                    writer = csv.writer(f, delimiter=';')
                    writer.writerows(dados_da_rajada)
                
                print(f"Rajada de {len(dados_da_rajada)} medidas salva com sucesso no arquivo CSV.")
                            
except Exception as e:
    print(f"\nOcorreu um erro: {e}")

print(f"\nPrograma finalizado. Coletas salvas em '{nome_arquivo}'.")
