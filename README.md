# 🌐 SDIS — Sistemas Distribuídos

![C](https://img.shields.io/badge/C-ONC%20RPC-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-JDK%2011+-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-Protobuf-244C5A?style=flat-square)
![SOAP](https://img.shields.io/badge/SOAP-WSDL%20%2F%20XSD-00599C?style=flat-square)

Repositório da disciplina **Sistemas Distribuídos (SDIS)** com implementações práticas de comunicação entre processos e serviços distribuídos heterogêneos usando **ONC RPC**, **Sockets TCP**, **gRPC** e **SOAP/XML**.

---

## 📂 Estrutura do Repositório

```text
SDIS/
├── rpc/                # Soma distribuída com ONC RPC (C + rpcgen)
├── calc rpc/           # Calculadora distribuída com ONC RPC (C + rpcgen)
├── cpf-cnpj/           # Validador de CPF/CNPJ via Sockets TCP + JSON (Python + Java)
├── grpc-cpf-cnpj/      # Validador de CPF/CNPJ com gRPC e Protobuf (Python + Node.js)
└── soap-cpf-cnpj/      # Serviço Web SOAP 1.1, WSDL 1.1 e XML Schema XSD (Python + Java)
```

---

## 🧩 Projetos

| Pasta | Protocolo / Padrão | Servidor | Cliente | Destaques |
| :--- | :--- | :--- | :--- | :--- |
| `rpc/` | ONC RPC / XDR | C (`add_server.c`) | C (`add_client.c`) | Contrato `add.x` e `Makefile.add` |
| `calc rpc/` | ONC RPC / XDR | C (`calc_server.c`) | C (`calc_client.c`) | Calculadora com contrato `calc.x` |
| `cpf-cnpj/` | Sockets TCP + JSON | Python (`server.py`) | Java (`cliente.java`) | Servidor multithread e spec em `protocolo-cpf-cnpj.pdf` |
| `grpc-cpf-cnpj/` | gRPC + Protobuf (`proto3`) | Python (`servidor/server.py`) | Node.js (`cliente/client.js`) | Contrato `validador.proto`, `README.md` e `MANUAL_ESTUDO.md` |
| `soap-cpf-cnpj/` | SOAP 1.1 + WSDL 1.1 + XSD | Python (`server.py`) | Java (`Client.java`) | Validação estrita por `validador.xsd` e `validador.wsdl` |

---

## 🚀 Como Executar (Resumo)

### 1. ONC RPC (`rpc/` e `calc rpc/`)
```bash
# Em ambiente Linux com rpcbind e compilador C (gcc)
cd rpc
make -f Makefile.add
./add_server &
./add_client localhost
```

### 2. Sockets TCP + JSON (`cpf-cnpj/`)
```bash
cd cpf-cnpj
python server.py
# Em outro terminal:
java cliente.java
```

### 3. gRPC + Protobuf (`grpc-cpf-cnpj/`)
```bash
cd grpc-cpf-cnpj
python -m pip install grpcio grpcio-tools
npm --prefix cliente install
python servidor/server.py
# Em outro terminal:
node cliente/client.js CPF 52998224725
```

### 4. SOAP + WSDL + XSD (`soap-cpf-cnpj/`)
```bash
cd soap-cpf-cnpj
python -m pip install spyne lxml legacy-cgi
python server.py
# Em outro terminal:
java Client.java CPF 52998224725
```

> Para instruções detalhadas e exemplos completos, consulte os arquivos `README.md` internos de `grpc-cpf-cnpj/` e `soap-cpf-cnpj/`.
