# audio 태그를 사용해보자



HTML5 에서는 다른 플러그인 없이 오디오 / 비디오를 사용할 수 있습니다. 이전에는 동영상을 넣기위해 플래시, 실버라이트, 액티브x 등이 필요했지만 이제는 브라우저 자체에서 동영상 기능을 지원해주고 있습니다.

간단한예제

```
<audio controls src="http://media.w3.org/2010/07/bunny/04-Death_Becomes_Fur.oga"> Your user agent does not support the HTML5 Audio element. </audio>

```

<audio controls src="http://media.w3.org/2010/07/bunny/04-Death_Becomes_Fur.oga"> Your user agent does not support the HTML5 Audio element. </audio>

controls 속성을 넣어주면 위처럼 간단한 ui도 제공해줍니다.

| 이름       | 값                        | 설명                                                         |
| ---------- | ------------------------- | ------------------------------------------------------------ |
| src        | url                       | 비디오 소스의 url                                            |
| controls   | "controls", "", -         | 비디오의 재생, 볼륨 등 제어기들을 표시, "controls"나 공백이나 태그 안에 값 없이 controls만 적어줘도 적용된다. |
| loop       | "loop", "", -             | 반복 재생                                                    |
| autoplay   | "autoplay", "", -         | 자동 재생                                                    |
| mediagroup | 문자열                    | 같은 아이디로 묶어준 비디오와 오디오 스트림들 끼리 동기화 시켜주는 그룹으로 취급한다 |
| preload    | "none", "metadta", "auto" | "none": 사용자가 비디오를 필요로하지 않을 것이라고 명시, 미리 다운로드 하지 않음<br />"metadata": 사용자가 비디오를 필요로 하지 않을 것이지만, 기본 정보(크기, 첫 프레임, 비디오 길이, 등)는 가져온다.<br />"auto": 사용자가 비디오를 필요로 하고 미리 다운로드를 한다. (기본값) |



위의 속성들을 이용해서 간단하게 음악 플레이어를 만들 수 있습니다.

먼저 `useEffect` 를 이용하여 초기에 오디오태그에 대한 동작들을 정의합니다.

`loop` 의 기본값은 false 이고 데이터가 로드되었을때 (loadeddata) , 재생시간이 바뀌었을떄 (timeupdate), 그리고 볼륨 값을 설정합니다. 볼륨은 0 부터 1 사이의 값이기 때문에 100으로 나누어줬습니다.

```typescript
// MusicPlayer.tsx
  useEffect(() => {
    audio = document.getElementById('myaudio') as HTMLAudioElement;
    audio.loop = isRepeat;
    audio.addEventListener('loadeddata', () => setDuration(audio.duration));
    audio.addEventListener('timeupdate', () => setCurTime(audio.currentTime));
    audio.volume = volume / 100;

    return () => {
      audio.removeEventListener('loadeddata', () => setDuration(audio.duration));
      audio.removeEventListener('timeupdate', () => setCurTime(audio.currentTime));
    };
  }, []);

```

재생 / 일시정지, 반복재생 등의 기능은 audio의 `play`, `pause`, 등을 이용해 구현할 수 있습니다. 다시보니 재생 / 일시정지 도 `useEffect` 로 구현하는게 깔끔하겠네요.

```typescript
  const togglePlay = () => {
    if (isPlaying) {
      audio.pause();
    } else {
      audio.play();
    }
    setIsPlaying(!isPlaying);
  };

  const toggleRepeact = () => {
    setIsRepeat(!isRepeat);
  };

  useEffect(() => {
    audio.loop = isRepeat;
  }, [isRepeat]);
```



다음은 제가 제일 고생했던 재생위치를 바꾸는 함수입니다.

컨트롤러를 클릭해서 원하는 시점으로 이동할 수 있습니다. 구현방식은 다음과 같습니다.

1. 현재 클릭한 좌표의 x 값을 찾는다.
2. `offsetWidth`, `offsetLeft` 를 이용해 왼쪽에서 몇 % 만큼 떨어진 위치를 클릭한 것인지를 계산한다.
3. 계산된 % 만큼 전체 오디오 길이에서 몇 s 만큼의 시각으로 이동해야하는지 구한다.
4. 오디오의 `currentTime` 값을 세팅해준다.

```typescript
  const musicSeekHandler = (e: React.MouseEvent<HTMLDivElement, MouseEvent>) => {
    const el = e.target as HTMLElement;
    if (el.tagName !== 'DIV') return;

    const { clientX } = e;
    const { offsetWidth, offsetLeft } = e.currentTarget;
    const toPlay = ((clientX - offsetLeft) / offsetWidth) * 100;
    audio.currentTime = (duration * toPlay) / 100;
  };
```



볼륨조절 같은 경우는 material ui의 slider를 이용하였습니다. 볼륨을 조절하는 핸들러를 정의하고 slider의 props로 내려주면 slider를 움직일 때 마다 `volume` 값이 조절되는 방식입니다.

```typescript
  const handleChange = (event: any, newValue: number | number[]) => {
    setVolume(newValue as number);
    audio.volume = newValue as number / 100;
  };
```

```jsx
 <VolumeSlider volume={volume} handleChange={handleChange} />
```





글을쓰면서 알게된 점이지만 오디오태그에는 다양한 속성들이 있습니다. `defaultPlaybackRate`, `playbackRate`, `load` 등의 속성들, `seeking`, `seeked`, `ended` 등의 이벤트들을 이용해서 조금 더 다양한 동작들을 정의할 수 있을 것 같습니다.

[데모보러가기](http://101.101.163.55/home/detail-music/123)



# 출처

https://unikys.tistory.com/278