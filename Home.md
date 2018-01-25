Welcome to the ‘games’ wiki!
* This project is a set of small games and projects, just for _fun_
* This wiki is more a process _memorandum_ than a guidance
* I will list some interesting python _tricks_

## 1. 2048.py
### 1.1 What is it?
* what is 2048? A simple game see [2048 wikipedia](https://en.wikipedia.org/wiki/2048)  
* actions:  `['left','right','up','down','restart','exit']`  
* states:  `['game','win','lose','init','exit']`  
* env:  linux, python >=2.7  
* import:  curses, numpy, random  
* command:  `$ python 2048.py`  
* guidance:  [shiyanlou - a 2048 game by python in 200 lines](https://www.shiyanlou.com/courses/368/labs/1172/document)  
* state diagram:  
![2048 state diagram](https://dn-anything-about-doc.qbox.me/document-uid8834labid1172timestamp1468333673772.png/wm)  

### 1.2 Interests and tricks  

#### 1.2.1 PROBLEM: less code for checking and moving in _different directions_  

##### trick 1:  dictionary for lambda functions  
```
state2func = dict({  
    'game': game,  
    'win' : lambda: not_game('win'),  
    'lose': lambda: not_game('lose'),  
    'init': init  
})
```  
```
moves = {}  
moves['left'] = lambda field: np.array([move_left(row) for row in field])  
moves['right'] = lambda field: invert(moves['left'](invert(field)))  
moves['up'] = lambda field: (moves['left'](field.T)).T  
moves['down'] = lambda field: (moves['right'](field.T)).T
```   
  
##### trick 2:  define matrix 'transpose' and 'inverse'(horizontally) operation, the combination of which is equivalent to four direction operations. And thus I use numpy array for convinience.  
```
def invert(field):  
    return np.array([row[::-1] for row in field])  
def transpose(field):  
    return field.T  
```  

#### 1.2.2 Other tricks   

* **zip** (in-built) _amazing!!!_  

`zip`: Find a one-to-one correspondence between elements in different lists.  
l1: e11(key1) e12(key2) e13(key3)  
l2: e21(val1) e22(val2) e23(val3)  

Syntax:  
`zipped = zip(l1, l2) = zip([e11, e12, ..], [e21, e22, ..], ...) = [tuple(e11, e21), tuple(e12, e22), ...]`   
`dict(zip(lists)) = {l1_el1: l2_el1, l1_el2: l2_le2, ...}`  

Inference:  
`to_zip` <=> `iter(s)` <=> `[e11, e12], [e21, e22]`  
`zipped=zip(to_zip)` <=> `[iter(s)]` <=> `[(e11, e21), (e12, e22)]`   
`*zipped` <=> `iter(s)` <=> `[e11, e21], [e21, e22]`  
`zip(*zipped)` <=> `[iter(s)]` <=> `[(e11, e12), (e21, e22)]`  
`zip(*zipped*n)` <=> `[iter*n for iter in iters]` <=> `[(e11,e12,e11,e12,...),(e21,e22,e21,e22,...)]`  

eg1:    
```
>>> zip1 = zip([1,2],[3,4]) # 
[(1, 3), (2, 4)]
>>> zip2 = zip(*[(1,2),(3,4)]) #
[(1, 3), (2, 4)]
```    

eg2:  
`zip` inverse funcion (similar to tranpositation)
```
>>> zipped = zip([1,2],[3,4])
>>> zipped
[(1, 3), (2, 4)]
>>> zip(*zipped)
[(1, 2), (3, 4)]
```  

eg3:  `zip(*[iter(s)]*n)` -- One interesting usage, to repeat the _same_ iterator `n` times.  
```
>>> zipped = zip([1,2],[3,4])
>>> zipped
[(1, 3), (2, 4)]
>>> zip(*zipped*3)
[(1, 2, 1, 2, 1, 2), (3, 4, 3, 4, 3, 4)]
>>> zipped = zip([1])
>>> zip(*zipped*3)
[(1, 1, 1)]
```  

eg4:  
`ch2action = dict(zip(chs, actions * 2))`  

* **curse** (import curses): screen input and output control, equal to curse in C    

`curses.wapper(main)` means use a standard screen `stdscr` as an input of the main func.
```
stdscr.clear() # clear the screen
stdscr.getch() # get char
stdscr.addstr(string) # show string
```  

* **ord** (in-built)  

`ord(ch)` : getting ascii code for a char  

* **choice** (random)  

`choice(list)` : choose one item randomly  
eg: 
```
(i, j) = choice([(i, j) for i in range(self.width) for j in range(self.width) if (self.field[i][j] == 0)])
```  

* **any** (logic)    

`any(list)` : logic any for a list of True or False
eg: `any(any(item >= self.win_num for item in row) for row in self.field)`  

* **format**(str in-built)  

eg0: `'strleft{:^5}strright'.format(num)` where `^` means centered(align), `5` means width  

syntax:  
```
format_spec     ::=  [[fill]align][sign][#][0][width][grouping_option][.precision][type]
fill            ::=  <any character>
align           ::=  "<" | ">" | "=" | "^"
sign            ::=  "+" | "-" | " "
width           ::=  integer
grouping_option ::=  "_" | ","
precision       ::=  integer
type            ::=  "b" | "c" | "d" | "e" | "E" | "f" | "F" | "g" | "G" | "n" | "o" | "s" | "x" | "X" | "%"
```  

eg1: fill & align  
```
[in]:
for align, text in zip('<^>', ['left', 'center', 'right']):
    '{0:{fill}{align}16}'.format(text, fill=align, align=align)
[out]:
'left<<<<<<<<<<<<'
'^^^^^center^^^^^'
'>>>>>>>>>>>right'
```  

eg2: fill & align(<^>) & sign(+- ) & width & grouping_option
```
[in]:
'left{name:=>10}right{year:?<+10,}'.format(**dict({'name':'dabao','year':30000}))
[out]:
'left=====dabaoright+30,000???'
```




