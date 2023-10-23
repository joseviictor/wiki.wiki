# Sintaxe básica do Markdown

Isto vai fazer um título de nível 1.

## Título de nível 2

Usando dois '#' criamos um título de nível 2.

### Título de nível 3

Até um máximo de nível 6, usando ######.

## Parágrafos

Uma linha.
Outra linha.
Uma terceira linha.

Uma quarta linha, separada com uma linha em branco das anteriores.

## Listas

As listas são criadas utlizando +, - ou *

* Item 1
* Item 2
+ Item 3
- Item 4

Na prática utilizam-se símbolos diferentes para níveis diferentes

* Item 1
  + Subitem 1.1
  + Subitem 1.2
    - Subitem 1.2.1
  + Subitem 1.3
* Item 2

### Listas numeradas

1. batatas
2. cebola
3. alfaces
4. cogumelos
   1. item 4.1
   2. item 4.2
5. item 5

## Realces

_Itálico_ pode ser obtido metendo a entre dois underscores (\_assim\_) ou entre dois asteriscos '*' (\*assim\*). 

**Bold** pode ser obtido colocando dois asteriscos no início da palavra/frase pretendida e dois no final. \*\*assim\*\*.

~Texto rasurado~ está rasurado pois está entre dois '~', \~assim\~.

## Links

* Link para um site: [Github](https://github.com)
* Link para uma seção na mesma página: [Voltar para o início]()
* Link para um ficheiro no repositório: [README](../blob/main/README.md)
* Link para outra página do wiki: [página da sintaxe extendida](./Sintaxe-Extendida)

Utilizando links de referência:

[github]: https://github.com
[ualg]: https://ualg.pt
[google]: https://google.com

Podem utilizar o [site do google][google].

## Imagem

Inserir uma imagem é como inserir um link mas precedido de um ponto de exclamação '!'.

![markdown](https://cdn.hashnode.com/res/hashnode/image/upload/v1695562959410/3c77911f-b04e-459f-8928-d23df2b5d780.png?w=1600&h=840&fit=crop&crop=entropy&auto=compress,format&format=webp)

## Código

Para inserir blocos de código mete-se entre três ```:

```python 
if __name__ == '__main__':
    print('Hello World')
```

## Citação de texto

Para citar um texto deve-se iniciar a linha com >

> Era uma vez um texto que precisava ser citado.

## Separador

Para criar uma linha horizontal basta digitar três traços assim: '---'
---

