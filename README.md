# Códice JS

Portal de estudos de JavaScript para quem parte do iniciante e quer concluir a trilha, com aulas, documentação e exercícios no próprio navegador.

🌐 **Site:** [https://java-script-school.vercel.app/](https://java-script-school.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/JavaScript](https://github.com/JorgeRamalho/JavaScript)

## Sobre

O Códice JS reúne, num site estático, o caminho do iniciante à conclusão: léxico da linguagem, sala com as aulas em vídeo do Curso em Vídeo (Prof. Gustavo Guanabara), oficina de exercícios e área do aluno. O progresso fica gravado neste navegador, sem servidor de aplicação. A barra de status mostra nível, pontos, sequência de dias e liga.

## Funcionalidades

- Matrícula e entrada na área do aluno, com a senha guardada só como hash SHA-256 neste navegador
- Quatro trilhas: iniciante, intermediário, avançado e conclusão
- Sala de aula com reprodutor, notas de estudo e marcação de aula concluída (50 pontos)
- Documentação da linguagem, com busca, exemplos e ligação à aula correspondente
- Oficina com questões objetivas e atividades de código corrigidas por testes (40 pontos)
- Curva de aprendizado e painel da área do aluno com o que já foi concluído
- Download da folha de consulta e do mapa da trilha
- Console na página inicial para experimentar trechos de JavaScript

## Tecnologias

O repositório usa de fato:

- HTML, CSS e JavaScript (módulos ES no navegador)
- Node.js, apenas para o servidor local e para os testes
- Playwright, para os testes de interface

## Como executar

```bash
git clone https://github.com/JorgeRamalho/JavaScript.git
cd JavaScript
npm install
npm run dev
```

O portal abre em `http://127.0.0.1:4173`.

Os links de estilo, script e mídia partem da raiz do site, então o `index.html` precisa desse servidor. Abrir o arquivo direto no navegador não carrega o portal.

Para os testes de interface, rode `npm test`. O Playwright sobe o mesmo servidor na porta 4173.

## Estrutura do projeto

O mapa de pastas está em [docs/estrutura.md](docs/estrutura.md). A sessão, as camadas e o fluxo das telas estão em [docs/arquitetura.md](docs/arquitetura.md).

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Entrada do site |
| `pages/` | Cadastro, sala, exercícios, evolução, documentação e download |
| `js/` | Sessão, rotas, currículo e o script de cada tela |
| `css/` | Tokens visuais e folhas de estilo |
| `assets/` | Ícones e materiais para baixar |
| `docs/` | Documentação do repositório |
| `tests/` | Testes de interface com Playwright |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
