# Reconhecimento de Placas para Controle de Acesso

Sistema para portarias que captura a imagem de um veículo por câmera IP ou webcam, lê a placa por OCR e compara com as placas cadastradas no banco de dados.

Projeto acadêmico de Engenharia da Computação desenvolvido em dupla por Uriel da Conceição e Thiago. Este é um fork do [repositório original](https://github.com/USPaiva/Reconhecimento_de_Placas).

## Funcionalidades

- Login de operadores
- Cadastro de operadores, clientes, veículos e câmeras
- Captura de imagem e leitura da placa
- Registro de acessos

## Tecnologias

Python · OpenCV · Tesseract OCR · MySQL · Tkinter · PySimpleGUI

## Estrutura

```
sistema/   código da aplicação
BD/        script do banco de dados
docs/      requisitos, modelo de dados, apresentação, trabalho final e vídeo
```

## Como executar

1. Instale o MySQL e importe `BD/Placa.sql`.
2. Instale o [Tesseract OCR](https://github.com/tesseract-ocr/tesseract). O caminho esperado está em `sistema/CRUD/Filtros.py`.
3. Instale as dependências: `pip install -r requirements.txt`
4. Ajuste a conexão em `sistema/CRUD/Objetos/Conexao.py`.
5. Execute, em terminais separados:

```bash
python sistema/Tela_login.py
python sistema/Tela_Controle_Acesso.py
```

## Licença

MIT. Veja [LICENSE](LICENSE).
