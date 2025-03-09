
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
- **Quando**: ao estar dentro da sessão de gestos personalizáveis e depois de ter clicado em "cadastrar localização segura"  
- **Então**: o usuário será levado a sessão, na qual será aberto um mapa da localização mostrando sua posição atual e podendo clicar no mapa para definir um local seguro, a partir de um ponto e um raio em quilômetros definido pelo ponto.

---

#### Exceções

1. **Dispositivo sem GPS**:
   - **Dado**: que o cliente está logado como correntista e com um dispositivo sem GPS ou desligado   
   - **Quando**: ao estar dentro da sessão de gestos personalizáveis, após clicar em "cadastrar localização segura"
   - **Então**: o sistema retornará uma mensagem informando que a localização segura não esta disponível, solicitando para verificar o GPS no dispositivo 


*(Detalhes ainda não fornecidos para esta HU)*

### HU04: *(Detalhes ainda não fornecidos)*

### HU05: *(Detalhes ainda não fornecidos)*

---


---


---

