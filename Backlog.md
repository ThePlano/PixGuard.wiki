
### HU01: Como cliente correntista, quero entrar na sessão de cadastro de gestos personalizável

- **Dado**: que o cliente está logado como correntista e com um dispositivo móvel com câmera  
- **Quando**: Ao clicar na sessão de gestos personalizáveis  
- **Então**: O cliente será levado para a sessão de gestos personalizáveis  
- **Exceção**: 
  - Dado que o cliente está logado como correntista e sem um dispositivo móvel com câmera  
  - Ao clicar na sessão de gestos personalizáveis  
  - O cliente será levado para a sessão de gestos personalizáveis com uma informação na tela informando que a sessão não está disponível  

### HU02: Como cliente correntista, quero cadastrar um gesto personalizável

#### Cenário Principal
- **Dado**: que o cliente está logado como correntista e com um dispositivo móvel com câmera  
- **Quando**: ao estar dentro da sessão de gestos personalizáveis e depois de ter clicado em "cadastrar"  
- **Então**: a câmera do usuário abrirá, haverá um tempo para gravar seu gesto (repetido duas vezes), e será gravado no sistema  

---

#### Exceções

1. **Gestos Diferentes**:
   - **Dado**: que o cliente está logado como correntista e com um dispositivo móvel com câmera  
   - **Quando**: ao estar dentro da sessão de gestos personalizáveis, após clicar em "cadastrar", e a câmera do usuário gravar dois gestos diferentes  
   - **Então**: o sistema retornará uma mensagem informando que os gestos são diferentes e voltará para o ambiente de gravação  

2. **Ambiente com Pouca Luz**:
   - **Dado**: que o cliente está logado como correntista e com um dispositivo móvel com câmera  
   - **Quando**: ao estar dentro da sessão de gestos personalizáveis, após clicar em "cadastrar", e a câmera identificar um ambiente com pouca luz  
   - **Então**: o sistema retornará uma mensagem informando sobre a baixa iluminação e voltará para o ambiente de gravação  

3. **Rosto Fora de Enquadramento**:
   - **Dado**: que o cliente está logado como correntista e com um dispositivo móvel com câmera  
   - **Quando**: ao estar dentro da sessão de gestos personalizáveis, após clicar em "cadastrar", e a câmera gravar sem detectar o rosto ou sem estar dentro do círculo indicado  
   - **Então**: o sistema retornará uma mensagem orientando a reenquadrar o rosto e voltará para o ambiente de gravação  



### HU03: Como cliente correntista, quero cadastrar uma localização segura

#### Cenário Principal
- **Dado**: que o cliente está logado como correntista e com um dispositivo com GPS
- **Quando**: ao estar dentro da sessão de gestos personalizáveis e depois de ter criado um gesto personalizável e ter aceito adicionar uma localização e ter colocado uma localização valida no mapa, a partir de um ponto e um raio em quilômetros definido clicando
- **Então**: o usuário será informado que a localização foi salva com sucesso 

---

#### Exceções

1. **Dispositivo sem GPS**:
   - **Dado**: que o cliente está logado como correntista e com um dispositivo sem GPS ou desligado   
   - **Quando**: ao estar dentro da sessão de gestos personalizáveis e depois de ter criado um gesto personalizável e ter aceito adicionar uma localização 
   - **Então**: o sistema retornará uma mensagem informando que a localização segura não esta disponível, solicitando para verificar o GPS no dispositivo 

2. **Negação de cadastro de localização **:
   - **Dado**: que o cliente está logado como correntista e com um dispositivo sem GPS ou desligado   
   - **Quando**: ao estar dentro da sessão de gestos personalizáveis e depois de ter criado um gesto personalizável e não ter aceito adicionar uma localização 
   - **Então**: o usuário retornara para sessão anterior, finalizando o processo de cadastro de uma localização. 


### HU04: Como uma instituição financeira, quero bloquear uma transação pix 

#### Cenário Principal
- **Dado**: que o cliente está logado como correntista 
- **Quando**: o cliente tiver digitado a senha para realizar uma transação pix e o sistema PixGuard já tiver sido acionado e a localização for segura e gesto for considerado seguro 
- **Então**: então o sistema deve realizar a transação normalmente
---

#### Exceções

1. ** localização não segura **:
- **Dado**: que o cliente está logado como correntista 
- **Quando**: o cliente tiver digitado a senha para realizar uma transação pix e o sistema PixGuard já tiver sido acionado e a localização não for segura ou o gesto seguro não for considerado fraudulento 
- **Então**: então o sistema não deve realizar a transação e será retornado uma mensagem de indisponibilidade 


### HU05: *(Detalhes ainda não fornecidos)*

---


---


---

