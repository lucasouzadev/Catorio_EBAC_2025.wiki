# 1. Visão Geral

Descrição do Projeto: O projeto "CARTÓRIO" foi desenvolvido no âmbito do curso "TI do Zero ao Pro" da EBAC. Seu objetivo é simular um menu com funções básicas relacionadas à linguagem C, permitindo o cadastro, consulta, edição e exclusão de dados de usuários. O sistema utiliza PHP/C para o back-end e registros simples para armazenamento de dados.

***

**Funcionalidades Principais**:

* Cadastro de novos usuários.
* Consulta de informações dos usuários cadastrados.
* Edição de dados dos usuários.
* Exclusão de usuários.


***

# 2. Instalação

**Pré-requisitos**:

* Sistema operacional: Windows.
* Compilador C (por exemplo, GCC & Dev-C++).
* PHP instalado (se aplicável).

**Passos para Instalação**:

 - Clone o Repositório:

```bash
git clone https://github.com/lucasouzadev/Catorio_EBAC_2025.git
cd Catorio_EBAC_2025
```

 - Compile o Código:

```bash
gcc -o cartorio Main/cartorio_.c
```

 - Execute o Programa:

```bash
./cartorio
```

***

# 3. Uso

**Menu Principal: Ao executar o programa, você verá o seguinte menu**:

> 1. Cadastrar Usuário
> 2. Consultar Usuário
> 3. Editar Usuário
> 4. Excluir Usuário
> 5. Sair

 - Instruções:

* Cadastrar Usuário: Insira as informações solicitadas para adicionar um novo usuário.
* Consultar Usuário: Digite o ID ou nome do usuário para visualizar suas informações.
* Editar Usuário: Selecione o usuário e atualize os dados desejados.
* Excluir Usuário: Remova um usuário do sistema.
* Sair: Encerra o programa.

***

# 4. Estrutura do Projeto

**O projeto está organizado da seguinte forma**:

```bash
Catorio_EBAC_2025/
├── .github/
│   └── workflows/
│       └── c-cpp.yml
├── ilustração/
│   └── menu.png
│   └── consulta.png
│   └── delete.png
│   └── registro.png
├── Main/
│   └── cartorio_.c
├── README.md
└── LICENSE
```

* .github/workflows/c-cpp.yml: Configuração para integração contínua com GitHub Actions.
* ilustração/: Diagramas ilustrativos do projeto.
* cartorio_.c: Código-fonte principal do programa.
* README.md: Descrição geral do projeto.
* LICENSE: Informações sobre a licença do projeto.

# 5. Contribuição

**Contribuições são bem-vindas! Siga os passos abaixo para contribuir**:

1. Faça um Fork do Repositório.
2. Crie uma Branch para sua Feature:

```bash
git checkout -b minha-feature
```

3. Faça Commit das Suas Alterações:

```bash
git commit -m 'Adiciona minha nova feature'
```

4. Envie para o Repositório Remoto:

```bash
git push origin minha-feature
```

5. Abra um Pull Request.

# 6. Licença

Este projeto está licenciado sob a licença MIT. Consulte o arquivo [LICENSE](https://github.com/lucasouzadev/Catorio_EBAC_2025/blob/main/LICENSE) para mais informações.
