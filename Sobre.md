## Tema

[Vídeo de apresentação da aplicação](https://youtu.be/B2FZDs588r8)

O Tax Tracker foi desenvolvido pensando em profissionais autônomos e pequenas empresas contábeis que lidam com a documentação e declaração de impostos de diversos clientes, que diversas vezes enfrentam dificuldades em organizar os documentos necessários e manter controle sobre o status de várias declarações ao mesmo tempo. A falta de automação e centralização pode resultar em erros, atrasos e retrabalho.  

Essa plataforma busca simplificar o processo de gerenciamento de declarações de imposto de renda para contadores e pequenos escritórios contábeis, automatizando tarefas repetitivas e organizando documentos fiscais de maneira centralizada. Isso permitirá maior eficiência no acompanhamento de prazos e na geração de declarações corretas, ajudando a evitar erros que possam causar prejuízos financeiros aos clientes.

## Descrição do Sistema

O Tax Tracker é uma plataforma web voltada para contadores autônomos e pequenas empresas contábeis. Ele permite a gestão centralizada de declarações de imposto de renda de múltiplos clientes, com funcionalidades que facilitam o a organização de documentos fiscais de forma digital e segura e o acompanhamento de prazos.

### Funcionalidades Principais

1. Cadastro e Autenticação de Usuários:
   * Contadores podem se cadastrar e acessar uma área restrita onde gerenciam as declarações dos seus clientes.
   * Distinção entre usuários comuns (clientes) e administradores (contadores ou escritórios contábeis).
2. Gestão de Documentos:
   * Upload de documentos fiscais, como recibos, comprovantes e relatórios de despesas/deduções.
   * Organização de documentos por cliente e por período fiscal, garantindo fácil acesso e controle.
3. Alertas e Lembretes:
   * O sistema notifica os contadores sobre prazos importantes e documentos pendentes, garantindo que as declarações sejam entregues no prazo.
4. Gerenciamento de Múltiplas Declarações:
   * Os contadores podem gerenciar declarações de vários clientes simultaneamente, com uma interface amigável e organizada.
5. Área Administrativa:
   * Administradores podem gerenciar usuários, acessar relatórios de uso do sistema e manter o controle de segurança e integridade dos dados.

## Impacto Esperado

### Benefícios para os Contadores e Pequenas Empresas Contábeis:
* **Maior Organização**: Contadores podem gerenciar de forma eficiente os documentos e as declarações de diversos clientes em um único sistema centralizado.

### Benefícios para os Clientes:
* **Transparência e Acompanhamento:** Clientes podem acompanhar o progresso de suas declarações, aumentando a transparência do processo.
* **Segurança dos Dados:** O sistema garante que as informações fiscais e documentos dos clientes estejam armazenados de maneira segura e acessível.

## Requisitos Técnicos

### Tecnologias Utilizadas:
* **Backend:**
   * **PHP:** Responsável pelo gerenciamento das funcionalidades de backend e integração com o banco de dados.
* **Frontend:**
   * **HTML, CSS, JavaScript:** Usados para construir a interface de usuário.
   * *Bootstrap:* Framework CSS para garantir um design responsivo e moderno.
* **Banco de Dados:**
   * **MySQL:** Utilizado para armazenar informações de clientes, declarações e documentos.
* **Bibliotecas e Ferramentas:**
   * **jQuery:** Facilita a manipulação do DOM e a implementação de funcionalidades dinâmicas via AJAX.
   * **AJAX:** Para atualizar partes da página sem recarregá-la completamente, oferecendo uma melhor experiência ao usuário.
   * **Docker:** Para criar contêineres isolados que irão rodar os diferentes componentes da aplicação, garantindo que o sistema funcione da mesma forma em qualquer ambiente.
   * **Docker Compose:** Para orquestrar múltiplos contêineres com um único comando, facilitando a configuração e a manutenção do ambiente de desenvolvimento.

### Justificativa das Tecnologias:
* **PHP e MySQL** são amplamente utilizados em sistemas web, oferecem boa documentação e suporte, além de serem confiáveis para sistemas de médio porte.
* **Bootstrap** são amplamente utilizados em sistemas web, oferecem boa documentação e suporte, além de serem confiáveis para sistemas de médio porte.
* **Ajax e jQuery** garantem uma experiência dinâmica e interativa, essencial para funcionalidades como upload de documentos e preenchimento automático de campos sem recarregar a página.
* **Docker e Docker Compose** garantem a padronização do ambiente, facilidade de implantação e escalabilidade.