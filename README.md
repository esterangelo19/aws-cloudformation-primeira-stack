# Primeira Stack com AWS CloudFormation

Este repositório foi criado com o objetivo de **implementar sua primeira Stack usando o AWS CloudFormation**, documentando conceitos, anotações e exemplos práticos.  
Ele serve como **material de apoio** para estudos e futuras implementações na AWS.

---

## 🧩 O que é o AWS CloudFormation?
O AWS CloudFormation é um serviço que permite **modelar, provisionar e gerenciar recursos da AWS** de forma automatizada, utilizando arquivos de template em formato **YAML ou JSON**.

Esses templates definem os recursos que você deseja criar — como instâncias EC2, VPCs, buckets S3, funções Lambda, entre outros.

---

## 🧱 O que é uma Stack?
Uma **Stack** é um conjunto de recursos da AWS que são criados, atualizados ou excluídos como uma única unidade.  
Você define a infraestrutura no template e o CloudFormation se encarrega de criar todos os componentes de acordo com essa definição.

---

## 🚀 Passos para criar sua primeira Stack

1. **Acesse o console da AWS.**
2. Vá até o serviço **CloudFormation**.
3. Clique em **Create Stack > With new resources (standard)**.
4. Faça o upload de um template YAML (como o arquivo em `exemplos/template-simples.yaml`).
5. Defina um nome para sua stack e revise as configurações.
6. Clique em **Create Stack** e aguarde a criação dos recursos.

---

## 📘 Conteúdo do repositório

- `conceitos/` → Anotações teóricas e explicações detalhadas sobre o CloudFormation  
- `exemplos/` → Modelos práticos e guias para criar e excluir stacks  

---

## 💡 Boas práticas

- Sempre valide seus templates antes de criar a stack.
- Use **parâmetros e saídas** para tornar seus templates reutilizáveis.
- Armazene seus templates em um **controle de versão** (como o GitHub).
- Utilize **descrições claras** nos recursos para facilitar a manutenção.

---

## 🧠 Autor
Projeto desenvolvido por **Ester Ângelo** como parte de um estudo prático sobre infraestrutura como código (IaC) usando AWS CloudFormation.
