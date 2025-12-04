## 🗂 Coleção: `publications`

### **Descrição**
Armazena as publicações e conteúdos jornalísticos do site.

### **Estrutura do documento**

| Campo       | Tipo     | Descrição |
|-------------|----------|-----------|
| **_id**     | ObjectId | Identificador único gerado pelo MongoDB |
| **title**   | String   | Título da publicação |
| **description** | String | Resumo curto da publicação |
| **content** | String   | Conteúdo completo da publicação |
| **category** | String | Categoria da notícia (ex: “Impressão 3D”, “Tecnologia”, etc.) |
| **status**  | String   | Estado da publicação (“published”, “archived”) |
| **image_url** | String | URL da imagem armazenada no Cloudinary |
| **createdAt** | Date   | Data de criação do documento |
| **updatedAt** | Date   | Data da última atualização |
| **__v**     | Number   | Controle de versão interno do Mongoose |

### **Regras / Observações**
- **title**, **description**, **content**, **status** e **category** são campos obrigatórios.  
- **status** deve ser limitado a: `"archived"` ou `"published"`.  
- **createdAt** e **updatedAt** são gerados automaticamente pelo Mongoose.  

---

## 🗂 Coleção: `admin`

### **Descrição**
Armazena usuários administradores que podem gerenciar publicações.

### **Estrutura do documento**

| Campo       | Tipo     | Descrição |
|-------------|----------|-----------|
| **_id**     | ObjectId | Identificador único |
| **name**    | String   | Nome do administrador |
| **email**   | String   | E-mail utilizado para login |
| **password** | String  | Senha criptografada (bcrypt) |
| **role**    | String   | Função do usuário (ex: “admin”) |
| **createdAt** | Date   | Data de criação do documento |
| **updatedAt** | Date   | Data da última atualização |
| **__v**     | Number   | Controle de versão interno do Mongoose |

### **Regras / Observações**
- **email** deve ser único.  
- **password** sempre criptografado e seguir padrões de segurança.  
- A coleção representa apenas usuários administrativos.