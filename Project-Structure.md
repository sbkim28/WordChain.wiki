# Game Core
끝말잇기 게임을 진행할 때, 각각의 플레이어로부터 입력을 받고 그 결과를 바탕으로 게임을 진행해야 한다.

게임을 진행하는 클래스 Environment와 플레이어의 입력을 받는 클래스 Player가 필요하다.

## Player
Player에게는 자신의 턴이 왔음을 알려주는 notifyTurn, 입력된 단어를 반환하는 getWord, 단어 입력이 성공했는지를 알려주는 notifySuccessed 메써드가 필요하다.


### ConsoleInputPlayer
콘솔을 통해서 입력을 받는 Player.

### SocketPlayer
Socket 통신을 통해서 client로부터 입력을 받는 Player

## Environment
Environment는 플레이어의 입력을 처리하고 게임을 진행하는 과정이 필요하다. Environment에서 특정 플레이어의 턴이 되면 해당 플레이어의 Player#notifyTurn 메써드를 호출한다. 그 이후 Player#getWord를 통해서 해당 플레이어의 단어를 가져오고 해당 단어의 사용 가능 여부를 검사한다. 이후 검사 결과를 Player#notifySuccessed를 통해 알려주고 결과에 따라서 게임을 진행시킨다. 플레이어의 입력을 받다가 제한 시간을 초과하면 플레이어에게 게임이 종료되었음을 알린다.

## 게임 통신

Server Environment
Client Environment 가 필요하다.
Client Environment에 Player method를 delegate해야 한다.
<br>
Sever에서 수행하는 역할은 플레이어와 통신과 게임 진행.
Client에서 수행하는 역할은 서버와 통신과 플레이어 입력 처리 및 게임 display

<p>
Server <br>
- client1 <br>
-- displayer <br>
-- playerInputHandler <br>
- client2 <br>
-- displayer <br>
-- playerInputHandler <br>

</p>

<p>
ServerEnvironment <br>
- Player (ConsoleInputPlayer) <br>
- Player (SocketPlayer) <br>
ClientEnvironment <br>
- Player (ConsoleInputPlayer) <br>
- Player (SocketPlayer) <br>
</p>