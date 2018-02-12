
Avant de maîtriser les frameworks ou les outils, il me semble juste de mieux comprendre JS, au niveau de sa syntaxe, de sa philosophie, condition sine qua non pour que les progrès ne soient pas superficiels.

## Ma méthode

- lire du code source à partir d'articles ou de projets de qualité (personnes connues, qui semblent montrer un intérêt à bien écrire, suivant des bonnes pratiques)
- écrire du code source, sous forme de Kata afin de pouvoir se remettre la syntaxe et les concepts en tête
    - écrire du code Node. Avantage: très peu de choses à installer, on peut utiliser npm pour ajouter des librairires
    - écrire du code côté navigateur. Avantage: se remettre à bosser côté HTML/CSS. Faire le plus simple possible pour commencer (avant de penser à se mettre à WebPack, Browserify ou de tester TypeScript par exemple)
- pose des questions sur SO. Regarde comment la question sur les promises t'a permis de bien comprendre (et de t'y reporter). En plus, les personnes qui comprennent bien aiment y répondre, pour leur ego et pour gagner des points sur SO ;)

Aller jusqu'au bout de la compréhension. Aller lentement, mais à la fin, je dois sentir dans mon corps que j'ai compris, c'est à dire j'ai compris ce qui est écrit, j'ai écrit pourquoi (l'intention) et je saurais l'expliquer à quelqu'un d'autre. L'idéal serait que j'ai tellement bien compris que je suis capable de réutiliser ce que je viens de comprendre pour mes propres besoins.

## Quand je lis du code

- souffle, respire. C'est normal que ça fasse peur car ce n'est pas trivial. Et même si ça l'est pour certains, tu n'es pas en compétition avec eux.
- lis lentement, une chose après l'autre. C'est normal que tu avances de 2 lignes, puis recule de 3
- pose-toi des questions et essaie d'y répondre, l'une après l'autre
- dis-toi que la personne qui l'a écrite ne l'a pas pondu comme ça directement (vois comment toi même tu fais sur Codingame!)
- au final, fais-toi un avis sur ce que tu aies en train de lire (opinionated)
- tu as le droit de te sentir énervé si cela te donne de la force pour persévérer et te motive. Si tu perds ton énergie dans l'énervement, arrête
- si tu es fatigué, arrête sans te prendre la tête

## Choses à maîtriser

> Références  
https://codeburst.io/10-javascript-concepts-you-need-to-know-for-interviews-136df65ecce  
https://www.toptal.com/javascript/interview-questions
https://www.techrepublic.com/blog/software-engineer/javascript-interview-questions-and-answers/
[6 ways to declare functions](https://dmitripavlutin.com/6-ways-to-declare-javascript-functions/)

- 8 types: number (contenant 3 valeurs spéciales: Infinity, -Infinity, NaN), string, boolean, function, object, undefined, null, Symb
- 6 falsy values: false, "", 0, NaN, undefined, null
- fonctions
  -  [déclaration de fonction vs. expression de fonction](http://kangax.github.io/nfe/) : une fonction sans nom est forcément une expression
  - les 4 appels de fonction: comme une fonction, comme une méthode, comme un constructeur, par call/apply
  - portée: globale, de fonction, de bloc
  - environnement (ou contexte) lexical (statique = à la C / contexte de compilation) ou dynamique (à la LISP / contexte d'exécution)
  - spécificité des fonctions fat arrow : this vient du contexte lexical et non pas via le contexte d'exécution, pas d'attribut name (même si Firefox et Chrome en ajoute), pas d'accès à la variable arguments
  - hoisted: les déclarations (variable ou fonction) sont hissées en haut de leur portée, les initialisations ne le sont pas par contre. [Quizz](https://javascriptweblog.wordpress.com/2010/07/06/function-declarations-vs-function-expressions/)
  - gestion du this: par call/apply/bind, dans le cas d'un évènement du DOM
  - new et constructeur
  - arguments de fonction

- value/reference: les types primitifs seuls sont envoyés par valeur
- concepts fonctionnels: bind, call, apply. currying. closure (permet private data, memoization, génération de fonction dynamique?).
- API
    - méthodes String: join. substring. slice. split.
    - méthodes Array: 
        - immutable: join. fill. indexOf. keys. reverse. sort. slice. from.
        - mutable: splice. push. pop. shift. unshift
        - fonctionnel style: forEach. map. reduce. filter. sort. every. some
    - regex: test. match.
- concepts asynchrones: callback, promises, generator
- exports/module
- prototype: chaine. clone/assign
- debug: JSON.stringify. debugger.
- try catch error
- timer