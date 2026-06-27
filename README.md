# Portfólio - Adaelton M. Goulart

## Como adicionar screenshots dos projetos

Para adicionar os prints de cada projeto, siga estes passos:

1. **Coloque as imagens na pasta `images/`**
   - Organize por projeto, exemplo:
     - `images/somar-1.jpg`
     - `images/somar-2.jpg`
     - `images/ama-1.jpg`
     - `images/ama-2.jpg`
     - etc.

2. **Atualize o HTML** substituindo os placeholders:

   Encontre a seção de screenshots de cada projeto e substitua:
   ```html
   <div class="screenshot-item">
       <div class="screenshot-placeholder">Adicionar print 1</div>
   </div>
   ```

   Por:
   ```html
   <div class="screenshot-item">
       <img src="images/somar-1.jpg" alt="SOMAR - Print 1">
   </div>
   ```

3. **Formato recomendado das imagens:**
   - Formato: JPG ou PNG
   - Proporção: 16:9 (recomendado)
   - Tamanho: até 1MB por imagem (para melhor performance)
   - Nome: use nomes descritivos (ex: `somar-dashboard.jpg`, `somar-agenda.jpg`)

4. **Exemplo completo para o projeto SOMAR:**
   ```html
   <div class="project-screenshots">
       <h4>Screenshots</h4>
       <div class="screenshots-grid">
           <div class="screenshot-item">
               <img src="images/somar-1.jpg" alt="SOMAR - Dashboard">
           </div>
           <div class="screenshot-item">
               <img src="images/somar-2.jpg" alt="SOMAR - Agenda">
           </div>
       </div>
   </div>
   ```

## Estrutura de pastas

```
public/portifolio/
├── index.html
├── images/
│   ├── somar-1.jpg
│   ├── somar-2.jpg
│   ├── ama-1.jpg
│   ├── ama-2.jpg
│   ├── rrb-1.jpg
│   ├── rrb-2.jpg
│   ├── clinica-1.jpg
│   ├── clinica-2.jpg
│   ├── medcopilot-1.jpg
│   ├── medcopilot-2.jpg
│   ├── educare-1.jpg
│   ├── educare-2.jpg
│   ├── Untitled.png
│   ├── Untitled1.png
│   ├── maindraw.jpeg
│   ├── maindraw1.jpeg
│   └── maindraw2.jpeg
└── README.md
```

## Dicas

- Use imagens de alta qualidade, mas otimizadas
- Certifique-se de que as imagens mostram as funcionalidades principais de cada projeto
- Mantenha um padrão visual consistente entre os prints
- Teste a página após adicionar as imagens para garantir que estão carregando corretamente
