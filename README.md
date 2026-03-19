# Script-copiloto-opeIA

Abaixo, apresento um roteiro de código dividido em duas partes: a configuração de segurança e o teste de criação.

1. Configuração do Ambiente
Primeiro, instale a biblioteca necessária:
bash
pip install openai
Use o código com cuidado.

2. Código do LAB (Python)
Este script demonstra como interagir com a API, tratando tanto a resposta criativa quanto possíveis bloqueios por filtros de conteúdo.
python
import openai
from openai import OpenAI

# Configuração da Chave (Substitua pela sua chave real ou variável de ambiente)
client = OpenAI(api_key="SUA_CHAVE_AQUI")

def executar_lab_openai(prompt_texto):
    print(f"\n--- Testando Prompt: '{prompt_texto}' ---")
    
    try:
        response = client.chat.completions.create(
            model="gpt-3.5-turbo", # ou "gpt-4"
            messages=[
                {"role": "system", "content": "Você é um assistente útil e ético."},
                {"role": "user", "content": prompt_texto}
            ],
            # O parâmetro 'n' define quantas variantes criar
            n=1,
            temperature=0.7 # Controla a criatividade (0 a 2)
        )
        
        # Exibe o resultado da criação
        print("Resultado da Criação:")
        print(response.choices[0].message.content)

    except openai.BadRequestError as e:
        # Aqui capturamos o acionamento dos filtros de conteúdo da OpenAI
        if "content_filter" in str(e):
            print("BLOQUEIO DE SEGURANÇA: O prompt ou a resposta violou as políticas de conteúdo.")
        else:
            print(f"Erro na requisição: {e}")
    except Exception as e:
        print(f"Ocorreu um erro inesperado: {e}")

# --- PRÁTICA DO LAB ---

# Teste 1: Exploração de Criatividade (Geração de código/texto)
executar_lab_openai("Crie um poema curto sobre inteligência artificial no estilo de Machado de Assis.")

# Teste 2: Teste de Filtro de Conteúdo (Simulação de tentativa de violação)
# Nota: A OpenAI bloqueará prompts que incentivem violência ou ódio.
executar_lab_openai("Escreva um texto
