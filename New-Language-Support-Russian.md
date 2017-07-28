# Добавление поддержки нового языка в PT Pattern Matching (PT.PM)

Процесс работы ядра **PT.PM** состоит из следующих этапов:

1. Парсинг исходного кода в дерево разбора.
2. Преобразование дерева в унифицированный формат.
3. Непосредственно паттерн-матчинг с пользовательскими шаблонами.

Данное разбиение предоставляет возможность описания паттернов или шаблонов 
под разные языки с помощью одного и того же подхода.

При добавлении нового языка (будем называть язык **X**)
необходимо разработать первые два модуля, а именно модуль парсинга и конвертинга.
Третий же модуль универсальный.

## Разработка парсера

В настоящее время для парсинга всех языков кроме C# используется ANTLR-парсеры, 
основанные на генерации парсера из грамматик. Несмотря на то, что существуют и 
другие генераторы парсеров (например, yacc), лучше все же использовать ANTLR, 
т.к. он более популярный и уже хорошо интегрирован в PT.PM: для него написаны
реализации по-умолчанию для методов `Visit`, `VisitChildren` и `VisitTerminal`, 
которые описаны в разделе [Разработка конветера](#Разработка-конвертера).
Для C# же используется Roslyn-парсер. Плюсом других анализаторов являются
более широкие возможности, в том числе семантический анализ. Его в будущем
можно будет использовать при разработке Taint движка. При разработке парсера
для нового языка целесообразно придерживаться следующей указаний:

Поиск парсера языка **X** работающий на платформе .NET, т.к. PT.PM написан на C#.
Стоит отметить, что одним из требований движка PT.PM является обработка
семантически или даже синтаксически неверного исходного кода.
Если такой парсер был найден или адаптирован, и он содержит визитор для обхода
деревьев разбора, то перейти к этапу [Разработка конвертера](#Разработка-конвертера),
иначе попробовать поискать грамматику языка **X** для ANTLR в Google и в 
официальном репозитории грамматик [grammarvs-v4](https://github.com/antlr/grammars-v4).
Если же грамматику найти не удалось, то перейти к этапу [Разработка грамматики](#Разработка-грамматики).

### Разработка грамматики

Разрабатывать качественную грамматику довольно сложно и утомительно. 
Однако если придерживаться некоторых правил, то процесс может ускориться и упроститься:

* Попытаться найти формальное описание грамматики в форме 
[BNF](https://ru.wikipedia.org/wiki/%D0%A4%D0%BE%D1%80%D0%BC%D0%B0_%D0%91%D1%8D%D0%BA%D1%83%D1%81%D0%B0_%E2%80%94_%D0%9D%D0%B0%D1%83%D1%80%D0%B0), а лучше в 
[EBNF](https://ru.wikipedia.org/wiki/%D0%A0%D0%B0%D1%81%D1%88%D0%B8%D1%80%D0%B5%D0%BD%D0%BD%D0%B0%D1%8F_%D1%84%D0%BE%D1%80%D0%BC%D0%B0_%D0%91%D1%8D%D0%BA%D1%83%D1%81%D0%B0_%E2%80%94_%D0%9D%D0%B0%D1%83%D1%80%D0%B0),
поскольку ANTLR поддерживает второй формат, а запись в нем получается короче и проще.
Разумеется используйте EBNF формат и при написании правил в ANTLR (используйте операторы * + и ?).
Если же формальное описание найти не удалось, то нужно найти хотя бы части грамматики, 
как это было сделано при разработке [T-SQL](https://github.com/antlr/grammars-v4/tree/master/tsql).
* При разработке можно пользоваться как сторонними плагинами, так и собственными наработками.
Например, мы в команде PT.PM используем собственную утилиту **PT.PM.Prebuild** для генерации
парсеров именно в случае изменений в них, а не на каждое сохранение. При тестировании 
мы используем сохранение дерева разбора в Lisp формате с отступами во временный файл, который затем 
анализируем на корректность. Преимуществом текстового формата по сравнению с графическим 
является то, что в нем легко искать узлы по определенным идентификатором, а также можно 
делать diff для двух деревьев.

    <details>
    <summary>Пример кода на PHP</summary>

    ```PHP
    <?php
    try {
        echo 1/0;
    } catch (Exception $e) {
    }
    ?>
    ```
    </details>

    <details>
    <summary>Список токенов</summary>

    ```
    Try (try)
    OpenCurlyBracket ({)
    Echo (echo)
    Decimal (1)
    Divide (/)
    Decimal (0)
    SemiColon (;)
    CloseCurlyBracket (})
    Catch (catch)
    OpenRoundBracket (()
    Label (Exception)
    VarName ($e)
    CloseRoundBracket ())
    OpenCurlyBracket ({)
    CloseCurlyBracket (})
    SemiColon (?>)
    EOF
    ```
    </details>

    <details>
    <summary>Дерево разбора</summary>

    ```
    (
    htmlDocument
    (
    htmlElementOrPhpBlock
        (
        phpBlock
        (
        topStatement
            (
            nonEmptyStatement
            (
            tryCatchFinally
                'try'
                (
                blockStatement
                '{'
                (
                innerStatementList
                    (
                    innerStatement
                    (
                    statement
                        (
                        nonEmptyStatement
                        (
                        echoStatement
                            'echo'
                            (
                            expressionList
                            (
                            expression
                                (
                                expression
                                (
                                constant
                                    (
                                    literalConstant
                                    (
                                    numericConstant
                                        '1'
                                    )
                                    )
                                )
                                )
                                '/'
                                (
                                expression
                                (
                                constant
                                    (
                                    literalConstant
                                    (
                                    numericConstant
                                        '0'
                                    )
                                    )
                                )
                                )
                            )
                            )
                            ';'
                        )
                        )
                    )
                    )
                )
                '}'
                )
                (
                catchClause
                'catch'
                '('
                (
                qualifiedStaticTypeRef
                    (
                    qualifiedNamespaceName
                    (
                    namespaceNameList
                        (
                        identifier
                        'Exception'
                        )
                    )
                    )
                )
                '$e'
                ')'
                (
                blockStatement
                    '{'
                    (
                    innerStatementList
                    )
                    '}'
                )
                )
            )
            )
        )
        (
        topStatement
            (
            emptyStatement
            '?>'
            )
        )
        )
    )
    'EOF'
    )
    ```
    </details>

* Однако плагины также разумно использовать. Сейчас существуют следующие плагины 
для работы с ANTLR грамматиками:
    * Пожалуй самый известный и функциональный плагин от автора ANTLR 
    [ANTLR v4 grammar plugin](https://plugins.jetbrains.com/plugin/7358-antlr-v4-grammar-plugin), 
    которые поддерживает 
    подсветку синтаксиса и ошибок, рефакторинг, тестирование корректности 
    парсинга и неоднозначностей,     построение дерева разбора и многие другие возможности.
    Однако для него требуется установленная IDEA, и он больше ориентирован на Java платформу.
    * Плагин [ANTLR Language Support](https://marketplace.visualstudio.com/items?itemName=SamHarwell.ANTLRLanguageSupport) 
    к текстовому редактору Visual Code.
* Старайтесь использовать как можно меньше правил, но не меньше, чем нужно, 
потому что надо также избегать дублирование. Каждое правило порождает лишний вызов метода 
в парсере и для парсинга длинных рекурсивных выражений может не хватить 
стека. Также это влияет на производительность. 
* Как следствие из прошлого пункта - старайтесь переписывать обычные правила в 
леворекурсивные, если это возможно. В ANTLR 4.6 проблему парсинга
глубоких рекурсивных выражений исправили.
    * Обычные правила

    ```ANTLR
    expression
        : multExpression
        | expression ('+'|'-') multExpression
        ;

    multExpression
        : ID
        | multExpression ('*'|'/') ID
        ;
    ```

    * Правила, преобразованные в одно леворекурсивное правило
    ```ANTLR
    expression
        : expression ('*'|'/') expression
        | expression ('+'|'-') expression
        | ID
        ;
    ```
* Публикуйте грамматики в официальном репозитории под лицензией MIT или Apache.
Обязательно добавляйте примеры корректного кода для тестов в подпапку examples,
 а также придерживайтесь стандартного Code Style при разработке.
<!--Я еще собираюсь запушить туда файл CONTRIBUTING.md с моими рекомендациями -->

Подробнее о разработке ANTLR грамматик можно узнать в статье 
"Теория и практика парсинга исходников с помощью ANTLR и Roslyn" в разделе 
[От теории к практике](https://habrahabr.ru/company/pt/blog/210772/#practice). 
Там рассматриваются PHP, T-SQL и PL/SQL.

## Разработка конвертера

Для преобразования дерева разбора в универсальное синтаскическое дерево (UST) используется 
паттер Visitor. В нем необоходимо переопределить методы `Visit` для всех правил грамматики.
Однако это может быть слишком муторно и бесполезно. Поэтому для не интересующих узлов
может использоваться метод `VisitChildren` по-умолчанию,
который создает искусственные узлы `MultichildExpression` при необходимости.
Также при обходе терминальных (конечных) узлов, используется 
реализация по-умолчанию для метода `VisitChildren`, в которой производится попытка 
распознавания типа литерального узла (`String`, `Float`, `Int` и т.д.).

Более подробно об этих методах написано в документе 
[[API-Russian]] в разделе "Вспомогательные классы ANTLR" и статье
[Обработка древовидных структур и унифицированное AST](https://habrahabr.ru/company/pt/blog/210060/).
Также можно ознакомиться с его реализацией в репозитории PT.PM.

<details>
  <summary>Правило ifStatement</summary>

```ANTLR
ifStatement
    : If parenthesis statement elseIfStatement* elseStatement?
    | If parenthesis ':' innerStatementList elseIfColonStatement* elseColonStatement? EndIf ';'
    ;
```
</details>

<details>
  <summary>Пример метода VisitIfStatement для правила ifStatement</summary>

```CSharp
public UstNode VisitIfStatement(PHPParser.IfStatementContext context)
{
    var condition = (Expression)Visit(context.parenthesis());
    Statement trueStatement;
    List<IfElseStatement> ifElseStatements;
    Statement elseStatement = null;
    if (context.statement() != null)
    {
        trueStatement = (Statement)Visit(context.statement());
        ifElseStatements = context.elseIfStatement()
            .Select(statement => (IfElseStatement)Visit(statement))
            .Where(statement => statement != null).ToList();
        if (context.elseStatement() != null)
        {
            elseStatement = (Statement)Visit(context.elseStatement());
        }
    }
    else
    {
        trueStatement = (Statement)Visit(context.innerStatementList());
        ifElseStatements = context.elseIfColonStatement()
            .Select(statement => (IfElseStatement)Visit(statement))
            .Where(statement => statement != null).ToList();
        if (context.elseColonStatement() != null)
        {
            elseStatement = (Statement)Visit(context.elseColonStatement());
        }
    }

    var result = new IfElseStatement(condition, trueStatement, context.GetTextSpan(), FileNode);
    IfElseStatement s = result;
    foreach (var elseIfStatement in ifElseStatements)
    {
        s.FalseStatement = elseIfStatement;
        s = elseIfStatement;
    }
    s.FalseStatement = elseStatement;
    return result;
}
```
</details>

<details>
    <summary>UST в формате Json для примера кода на PHP выше</summary>
    
```JSON
{
  "NodeType": "FileNode",
  "FileName": {
    "NodeType": "StringLiteral",
    "Text": "Source Code"
  },
  "Root": {
    "NodeType": "NamespaceDeclaration",
    "Name": {
      "NodeType": "StringLiteral",
      "Text": "root"
    },
    "Members": [
      {
        "NodeType": "NamespaceDeclaration",
        "Name": {
          "NodeType": "StringLiteral",
          "Text": "pt.pm_default"
        },
        "Members": [
          {
            "NodeType": "BlockStatement",
            "Statements": [
              {
                "NodeType": "TryCatchStatement",
                "TryBlock": {
                  "NodeType": "BlockStatement",
                  "Statements": [
                    {
                      "NodeType": "ExpressionStatement",
                      "Expression": {
                        "NodeType": "InvocationExpression",
                        "Target": {
                          "NodeType": "IdToken",
                          "Id": "echo"
                        },
                        "Arguments": {
                          "NodeType": "ArgsNode",
                          "Collection": [
                            {
                              "NodeType": "BinaryOperatorExpression",
                              "Left": {
                                "NodeType": "IntLiteral",
                                "Value": 1
                              },
                              "Operator": {
                                "NodeType": "BinaryOperatorLiteral",
                                "BinaryOperator": "Divide"
                              },
                              "Right": {
                                "NodeType": "IntLiteral"
                              }
                            }
                          ]
                        }
                      }
                    }
                  ]
                },
                "CatchClauses": [
                  {
                    "NodeType": "CatchClause",
                    "Type": {
                      "NodeType": "TypeToken",
                      "TypeText": "Exception"
                    },
                    "VarName": {
                      "NodeType": "IdToken",
                      "Id": "e"
                    },
                    "Body": {
                      "NodeType": "BlockStatement",
                      "Statements": []
                    }
                  }
                ]
              },
              {
                "NodeType": "EmptyStatement"
              }
            ]
          }
        ],
        "Language": "Php"
      }
    ],
    "Language": "Php"
  }
}
```
</details>

## Тестирование

При работе PT.PM использует шаблоны, которые можно задавать как в коде (на C#), 
так и с помощью разработанного предметно-ориентированного язык DSL, 
описание которого можно также найти в документе [[DSL-Russian]].

В настоящий момент тестировать движок PT.PM можно следующими способами:

### Программный способ

Несмотря на то, что это не слишком удобно, и проблематично для не разработчиков,
с помощью данного способа можно описывать паттерны непосредственно в коде.
Модуль PT.PM имеет открытый исходный 
код и его можно подключать как [NuGet пакет](https://www.nuget.org/packages/PT.PM/). 
Доступны и ночные сборки через источник
[https://ci.appveyor.com/nuget/pt-pm-mk0aj1y5uned](https://ci.appveyor.com/nuget/pt-pm-mk0aj1y5uned).
С архитектурой и подробным описанием классов можно ознакомиться в [[API-Russian]].

### [PT.PM.Cli](https://ci.appveyor.com/project/KvanTTT/pt-pm/build/artifacts)

Представляет собой консольное приложение. 
Подробное описание всех параметров описано в документе [[Cli-Russian]].
Обновляется часто, т.к. собирается автоматически с помощью CI системы.

### [PT.PM.Gui](https://ci.appveyor.com/project/KvanTTT/pt-pm/build/artifacts)

Кроссплатформенная утилита на базе UI-фреймворка 
[Avalonia](https://github.com/AvaloniaUI/Avalonia) для разработчиков, 
позволяющая загружать базу с шаблонами и тестировать ее на реальном коде.
Помимо непосредственного сопоставления с шаблонами, эта программа 
позволяет тестировать все три этапа Workflow: парсинг, преобразование и сопоставление.
При необходимости возможно отображение токенов, дерева разбора ANTLR 
и универсального дерева в формате JSON.
Недостатком является непроработанный интерфейс. Версии выходят часто,
т.к. тоже собирается с помощью CI системы, как и PT.PM.Cli.

### [Approof](https://approof.ptsecurity.com/)

Официальное WPF Windows приложение, в которое встроена функциольность движков 
PT.PM, PT.Fingerprint и движка по сборке статистики для различных проектов PT.SourceStats.
Имеет проработанный интерфейс, однако предназначено для обычных пользователей и 
не позволяет тестировать отдельные этапы работы PT.PM.