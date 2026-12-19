## Relatório Técnico — Análise de Ransomware Educacional em Python
  Aviso Educacional e Ético: Este documento tem finalidade estritamente educacional e defensiva (análise de ameaças, threat modeling e resposta a incidentes). Não utilize ou adapte scripts de criptografia destrutiva em sistemas sem autorização explícita.

## Visão Geral
  O código analisado representa um protótipo didático de ransomware simétrico escrito em Python utilizando a biblioteca cryptography (módulo Fernet). Em cenários reais, ransomwares combinam criptografia assimétrica e simétrica para impedir que a vítima recupere a chave localmente, além de empregarem técnicas de persistência, movimentação lateral e exfiltração de dados. 
  No exemplo fornecido, o escopo é restrito a um diretório local (test_files) e a geração da chave ocorre no próprio host.

## Arquitetura e Fluxo de Execução
- Geração de chave (gerar_chave): cria uma chave simétrica Fernet e a salva em disco (chave.key).

- Descoberta de alvos (encontrar_arquivos): percorre recursivamente o diretório alvo ignorando o próprio script (com erro de digitação no nome) e arquivos .key.

- Criptografia (criptografar_arquivo): lê cada arquivo em modo binário, aplica Fernet.encrypt() e sobrescreve o conteúdo original.

- Nota de resgate (criar_mensagem_resgate): grava leia isso.txt com instruções fictícias de pagamento.

- Orquestração (main): integra as etapas anteriores e imprime confirmação no console.

## Análise Detalhada do Código
1. Imports e Dependências
```
from cryptography.fernet import Fernet
import os
```

