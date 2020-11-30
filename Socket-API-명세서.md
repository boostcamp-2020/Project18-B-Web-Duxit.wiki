## 용어 정리

### 플레이어 네이밍

- **Teller** : 해당 턴의 주제를 정하는 사람 (스토리텔러, 이야기꾼)
- **Guesser** : Teller의 주제를 보고 카드를 선택하고 최종 카드를 선택하는 사람
- **Player** : Teller + Guesser (게임에 참여하고 있는 모든 사람)

### 화면 네이밍
- **scoreBoard** : 오리가 징검다리 있는 테두리 화면

# Socket API 명세서
> 11.23 오후 회의에서 작성


| method | desc             |
| ------ | ---------------- |
| Emit   | 클라이언트에서 서버로 보내는 것 |
| On     | 서버에서 클라이언트로 보내는 것 |


## Main
### 방 코드의 유효성 체크
>  방 입장하기 전에 코드가 유효한지 체크
- request

```http
GET /rooms/{roomId}
```

### 방 개설
- request

```http
POST /rooms
```

#### response



## Common(좌측, 우측탭)

### On
|     event name    |        args        | callback | description |
|:-----------------:|:------------------:|:--------:|:-----------:|
|    'send chat'    | { message: string } | 받아온 채팅 데이터를 채팅창에 추가 | 플레이어가 채팅을 전송했을 때  |
|    'get players'    | { total: int, players: Array<user> } | 전체 인원 수와 플레이어의 정보를 좌측 탭에 렌더링 | 전체 플레이어의 정보  |


### Emit
| event name  |      callback       |  description   |
|:-----------:|:-------------------:|:--------------:|
| 'send chat' | { message: string } | 나의 채팅 전송 |
// 다음 주 음성채팅 추가
// 음성 채팅 참여 여부

## 대기실
> 게임이 시작하기 전에 게임 시작을 기다리는 상태

#### players data type

```json=
players = [
    {
        playerID : string,
        nickname: string,
        color: string,
        isReady: boolean
    },
]
```

### On
|   event name    |                         args                          |                 callback                 |                     description                      |
|:---------------:|:-----------------------------------------------------:|:----------------------------------------:|:----------------------------------------------------:|
|    'enter room'    |    { nickname: string, color: string, roomID: string, players: players }                   |                                          |                     처음 룸에 입장했을 때 서버에서 랜덤한 닉네임과 색을 가져온다   |
| 'update player' | { playerID: string, nickname: string, color: string } |                                          | 새로운 플레이어 참여 혹은 플레이어의 닉네임, 색 변화 |
|  'exit player'  |                 { playerID: string }                  |                                          |                  다른 플레이어 나감                  |
| 'ready player'  |        { playerID: string, isReady: boolean }         |                                          |              다른 플레이어의 준비 여부               |
|   'all ready'   |                          {}                           | 5초 안에 게임이 시작된다는 메시지 렌더링 |                  모든 플레이어 준비                  |
|  'game start'   |                          {}                           |                                          |                   게임 시작 이벤트                   |
|  'game start aborted'   |                          {}                           |                                          |                   게임 시작 이벤트 중단         |


### Emit
|   event name   |        args        | callback |              description              |
|:--------------:|:------------------:|:--------:|:-------------------------------------:|
| 'join player'  |         {roomID: string}         |   Text   |   나의 참가 (서버에서 room에 join 시켜줌)    |
| 'update player' | {nickname: string, color: string} |   Text   |     내가 정보를 변경했을 때      |
| 'ready player' | {isReady: boolean} |   Text   |     나의 준비 여부      |
| 'exit player'  |         {}         |   Text   | 나의 나감  (확실히 필요한지 모르겠음) |

## who is teller
> 여기서 모두가 카드를 받아야 된다.
> 매 라운드마다 6장을 모든 플레이어에게 전달해야 된다.

### On

| event name       | args  | callback | description               |
| ---------- | ---- | -------- | ------------------------- |
| 'get round data' | { isTeller: boolean, card: Array<Card> } ||카드와 텔러에 관련된 정보 받아오기|


## teller select card
> teller가 해당 라운드의 카드와 주제를 선택했을 때
### On
| event name       | args  | callback | description               |
| ---------- | ---- | -------- | ------------------------- |
| 'teller time out' | { cardId: int, topic: string } | 받은 데이터를 state에 저장시킨 후 send teller decision 이벤트 발생 | Teller 선택시간 초과 |

### Emit
| event name       | args  | description               |
| ---------- | ---- | -------- | ------------------------- |
| 'send teller decision' | { cardId: int, topic: string } | Teller가 카드를 선택했을 때 |


## guesser select card
> gueeser가 topic에 맞는 카드를 선택하는 화면

### Emit
| event name | args | description |
| -------- | -------- | -------- |
| 'send guesser decision' | {cardId: int} | guesser가 카드를 선택했을 때 |

### On 
| event name       | args  | callback | description               |
| ---------- | ---- | -------- | ------------------------- |
| // 시간초과 |  |   |  |

## guesser waiting
> Teller가 카드를 고르는 것을 Guesser가 기다리고 있는 화면

### Emit
| event name | args | description |
| -------- | -------- | -------- |
| `/* TODO : 오리 움직이는거를 emit해야됨~~ */` |      |  |

### On 
| event name            | args              | callback            |        description        |
| --------------------- | ----------------- | ------------------- |:-------------------------:|
| 'get teller decision' | { topic: string } | 주제를 state에 저장 | 주제 선정이 완료되었을 때 |

## player waiting
> Guesser들이 카드를 고르는 것을 모든 player가 기다리는 화면

### Emit
| event name | args | description |
| -------- | -------- | -------- |
| `/* TODO : 오리 움직이는거를 emit해야됨~~ */` |      |  |

### On (= 서버에서 받았을때)
|       event name       |          args          | callback |              description               |
|:----------------------:|:----------------------:|:--------:|:--------------------------------------:|
| 'get guesser decision' |           {}           |          | 한명의 플레이어의 카드가 정해진 이벤트 |
|  'get all decisions'   | { cards: Array<Card> } |          |   모든 플레이어의 카드가 정해졌을 때   |


## mix card
```
추후 작성
```

## discussion
```
추후 작성
```

## vote
```
추후 작성
```

## vote result
```
추후 작성
```

## score board
```
추후 작성
```

## game end
```
추후 작성
```