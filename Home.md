Welcome to the ‘games’ wiki!
* This project is a set of small games and projects, just for _fun_
* This wiki is more a process _memorandum_ than a guidance
* I will list some interesting python _tricks_

## 1. 2048.py
### what is it
what is 2048?: [2048 wikipedia](https://en.wikipedia.org/wiki/2048)  
env: linux, python >=2  
import: curses, numpy, random  
command: `$ python 2048.py`  
guidance: [shiyanlou - a 2048 game by python in 200 lines](https://www.shiyanlou.com/courses/368/labs/1172/document)
state diagram:  
![2048 state diagram](https://dn-anything-about-doc.qbox.me/document-uid8834labid1172timestamp1468333673772.png/wm)
actions: ['left','right','up','down','restart','exit']  

### interests and tricks
**PROBLEM: less code for checking and moving in _different directions_**
* trick 1: dictionary for lambda functions
'state2func = dict({
    'game': game,
    'win' : lambda: not_game('win'),
    'lose': lambda: not_game('lose'),
    'init': init
})`
`moves = {}
moves['left'] = lambda field: np.array([move_left(row) for row in field])
moves['right'] = lambda field: invert(moves['left'](invert(field)))
moves['up'] = lambda field: (moves['left'](field.T)).T
moves['down'] = lambda field: (moves['right'](field.T)).T`
* trick 2: define matrix 'transpose' and 'inverse'(horizontally) operation, the combination of which is equivalent to four direction operations.
`def invert(field):
    return np.array([row[::-1] for row in field])
def transpose(field):
    return field.T
`
** Other tricks**
* zip: find one-to-one correspondance between elements in different list  
l1: e11(key1) e12(key2) e13(key3)  
l2: e21(val1) e22(val2) e23(val3)  

`zip(list1, list2, ..)` means `[tuple(list1_el1, list2_el1), tuple(el2, el2), ...]`
`dict(zip(lists))' means `{l1_el1: l2_el1, l1_el2: l2_le2, ...}`
`ch2action = dict(zip(chs, actions * 2))`
* 




