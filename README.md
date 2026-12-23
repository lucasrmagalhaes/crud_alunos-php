**Sistema Feito em PHP com CodeIgniter:** CRUD de Alunos.

---

**Campos:**
- [x] Nome
- [x] Endereço
- [x] Foto - JPG

---

**Entrega:**
- [x] Código Fonte Completo
- [x] Intruções de Instalação
- [x] Local de Armazenamento - Livre

---

**Extras:**
- [x] Código na Web - Permitindo o Teste Completo da Aplicação Desenvolvida

---

**Prazo:**
- [x] Mais Rápido Possível

---

**Itens Avaliados:**
- [x] Velocidade de Desenvolvimento
- [x] Qualidade
- [x] Documentação do Código e Soluções Dadas

---

**Iniciar o Projeto - 3 maneiras** <br>
- Download do arquivo ZIP no site oficial; 
- Clonar o repositório; e
- Via composer.

---

**Startar Local**
```php
php spark serve
```

---

**Migrate Alunos**
```php
php spark migrate:create alunos
```

---

### Configuração

```bash
composer install
cp env.example .env   # preencha os dados do seu MySQL
php spark migrate
php spark serve
```
