Commit [875189](https://github.com/s1lentq/ReGameDLL_CS/commit/875189fa247caefc13c6536d275e79c9c5b9cda9) and PR [#196](https://github.com/s1lentq/ReGameDLL_CS/pull/196) introduced new sv_alltalk modes. This wiki article should clarify all questions regarding to them.

### How to read. 
Every column contains teams and check mark (or :x:) determines whether team in the row can hear them. For example, if `sv_alltalk` is `2` then an alive counter-terrorist can hear hear his teammates, but can't hear spectators or terrorists. For sake of readability and size counter-terrorist is abbreviated CT and terrorists is abbreviated T.

### sv_alltalk "0"

 |Team|Alive CT :speaking_head:|Alive T :speaking_head:|Dead CT :speaking_head:|Dead T :speaking_head:|Spectator :speaking_head:|
 | -------------:  | :------: | :------: | :-----: | :-----: | :-------: |
 | Alive CT :ear: | :white_check_mark: | :x: | :x: | :x: | :x: |
 | Alive T :ear:  | :x: | :white_check_mark: | :x: | :x: | :x: |
 | Dead CT :ear:  | :white_check_mark: | :x: | :white_check_mark: | :x: | :x: |
 | Dead T :ear:   | :x: | :white_check_mark: | :x: | :white_check_mark: | :x: |
 | Spectator :ear:| :x:               | :x: | :x: | :x: | :white_check_mark: |


### sv_alltalk "1"

 |Team|Alive CT :speaking_head:|Alive T :speaking_head:|Dead CT :speaking_head:|Dead T :speaking_head:|Spectator :speaking_head:|
 | --------: | :------: | :------: | :-----: | :-----: | :-------: |
 | Alive CT :ear: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
 | Alive T :ear: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
 | Dead CT :ear: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
 | Dead T :ear:  | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
 | Spectator :ear: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |


### sv_alltalk "2"

 |Team|Alive CT :speaking_head:|Alive T :speaking_head:|Dead CT :speaking_head:|Dead T :speaking_head:|Spectator :speaking_head:|
 | --------: | :------: | :------: | :-----: | :-----: | :-------: |
 | Alive CT :ear: | :white_check_mark: | :x: | :white_check_mark: | :x: | :x: |
 | Alive T :ear:  | :x: | :white_check_mark: | :x: | :white_check_mark: | :x: |
 | Dead CT :ear: | :white_check_mark: | :x: | :white_check_mark: | :x: | :x: |
 | Dead T :ear:  | :x: | :white_check_mark: | :x: | :white_check_mark: | :x: |
 | Spectator :ear: | :x: | :x: | :x: | :x: | :white_check_mark: |


### sv_alltalk "3"

 |Team|Alive CT :speaking_head:|Alive T :speaking_head:|Dead CT :speaking_head:|Dead T :speaking_head:|Spectator :speaking_head:|
 | --------: | :------: | :------: | :-----: | :-----: | :-------: |
 | Alive CT :ear: | :white_check_mark: | :x: | :white_check_mark: | :x: | :x: |
 | Alive T :ear: | :x: | :white_check_mark: | :x: | :white_check_mark: | :x: |
 | Dead CT :ear: | :white_check_mark: | :x: | :white_check_mark: | :x: | :x: |
 | Dead T :ear: | :x: | :white_check_mark: | :x: | :white_check_mark: | :x: |
 | Spectator :ear: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |

### sv_alltalk "4"

 |Team|Alive CT :speaking_head:|Alive T :speaking_head:|Dead CT :speaking_head:|Dead T :speaking_head:|Spectator :speaking_head:|
 | --------: | :------: | :------: | :-----: | :-----: | :-------: |
 | Alive CT :ear:| :white_check_mark: | :white_check_mark: | :x: | :x: | :x: |
 | Alive T :ear:| :white_check_mark: | :white_check_mark: | :x: | :x: | :x: |
 | Dead CT :ear:| :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |                                               
 | Dead T :ear:| :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | 
 | Spectator :ear:| :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |

### sv_alltalk "5"

 |Team|Alive CT :speaking_head:|Alive T :speaking_head:|Dead CT :speaking_head:|Dead T :speaking_head:|Spectator :speaking_head:|
 | --------: | :------: | :------: | :-----: | :-----: | :-------: |
 | Alive CT :ear:| :white_check_mark: | :x: | :x: | :x: | :x: |
 | Alive T :ear:| :x: | :white_check_mark: | :x: | :x: | :x: |
 | Dead CT :ear:| :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |                                               
 | Dead T :ear:| :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | 
 | Spectator :ear:| :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |