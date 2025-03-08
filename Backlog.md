# Requisitos Funcionais (RF)


### HU01: Como cliente correntista, quero entrar na sessão de cadastro de gestos personalizável

- **Dado**: que o cliente está logado como correntista e com um dispositivo móvel com câmera  
- **Quando**: Ao clicar na sessão de gestos personalizáveis  
- **Então**: O cliente será levado para a sessão de gestos personalizáveis  
- **Exceção**: 
  - Dado que o cliente está logado como correntista e sem um dispositivo móvel com câmera  
  - Ao clicar na sessão de gestos personalizáveis  
  - O cliente será levado para a sessão de gestos personalizáveis com uma informação na tela informando que a sessão não está disponível  

### HU02: Como cliente correntista, quero cadastrar um gesto personalizável

- **Dado**: que o cliente está logado como correntista e com um dispositivo móvel com câmera  
- **Quando**: Ao estar dentro da sessão de gestos personalizáveis e depois de ter clicado em cadastrar  
- **Então**: A câmera do usuário abrirá e terá um tempo para gravar seu gesto, sendo repetido duas vezes e assim será gravado no sistema  
- **Exceções**:
  1. Caso o cliente esteja logado como correntista e com um dispositivo móvel com câmera:
      - Se gravar gestos diferentes, será apresentada uma mensagem informando que houve gestos diferentes, e o sistema retornará para o ambiente de gravação.
  2. Caso esteja em um ambiente de pouca iluminação e o sistema não reconheça o gesto:
      - Será apresentada uma informação dizendo que há pouca luz no ambiente, e o sistema retornará para o ambiente de gravação.
  3. Caso o gesto gravado não tenha o rosto ou não esteja gravado no enquadramento demonstrado na tela:
      - O sistema retornará uma informação dizendo para reenquadrar o rosto no modelo na tela e será necessário gravar novamente o gesto.

---


### HU03: Como cliente correntista, quero entrar na sessão de cadastro de localização segura

*(Detalhes ainda não fornecidos para esta HU)*

### HU04: *(Detalhes ainda não fornecidos)*

### HU05: *(Detalhes ainda não fornecidos)*

---


---


---

