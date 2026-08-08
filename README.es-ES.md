

<br>
<div align="center">
  <img src="gopher.png" alt="logo" width="200" height="auto" />
  <h1>GoEAGI</h1>
  <p>
    Una biblioteca de Go diseñada para integrarse sin problemas con EAGI de Asterisk, ofreciendo funcionalidades esenciales para una interacción y comunicación mejoradas.
  </p>

<!-- Badges -->
<p>
  <a href="https://github.com/andrewyang17/goEagi/graphs/contributors">
    <img src="https://img.shields.io/github/contributors/andrewyang17/goEagi" alt="contributors" />
  </a>
  <a href="">
    <img src="https://img.shields.io/github/last-commit/andrewyang17/goEagi" alt="last update" />
  </a>
  <a href="https://github.com/andrewyang17/goEagi/network/members">
    <img src="https://img.shields.io/github/forks/andrewyang17/goEagi" alt="forks" />
  </a>
  <a href="https://github.com/andrewyang17/goEagi/stargazers">
    <img src="https://img.shields.io/github/stars/andrewyang17/goEagi" alt="stars" />
  </a>
  <a href="https://github.com/andrewyang17/goEagi/issues/">
    <img src="https://img.shields.io/github/issues-raw/andrewyang17/goEagi" alt="open issues" />
  </a>
  <a href="https://github.com/andrewyang17/goEagi/blob/master/LICENSE">
    <img src="https://img.shields.io/github/license/andrewyang17/goEagi" alt="license" />
  </a>
</p>

<h4>
    <a href="https://github.com/andrewyang17/goEagi/issues/">Reportar error</a>
  <span> · </span>
    <a href="https://github.com/andrewyang17/goEagi/issues/">Solicitar función</a>
  </h4>
</div>

<br>

## Características

1. Transmisión de audio
2. Texto a voz de Google
3. Voz a texto de Google
4. Voz a texto de Microsoft Azure 
5. Voz a texto del servidor Vosk
6. Detección de actividad de voz
7. Generación de archivos de voz
8. Comandos para Asterisk

<br>

## Ejemplo de uso

### Texto a voz de Google
- Convierte texto a voz y reprodúcelo para el usuario.
- Puede consultar el código de idioma y el nombre de la voz [aquí](https://cloud.google.com/text-to-speech/docs/voices).
- Código de plan de marcación (dialplan) de ejemplo:
```sh
;GoogleTTS, playback message to the user
exten => 1234,1,Answer
exten => 1234,n,AGI(<build-script>, "What's up my buddy? how are you?", "en-GB", "en-GB-Neural2-A")
exten => 1234,n,Hangup
```
- Código Go de ejemplo:
```go
package main

import (
	"strings"
	"github.com/andrewyang17/goEagi"
)

func main() {
	eagi, err := goEagi.New()
	if err != nil {
		os.Stdout.WriteString(fmt.Sprintf("error: %v", err))
		os.Exit(1)
	}

	content := strings.TrimSpace(eagi.Env["arg_1"])
	languageCode := strings.TrimSpace(eagi.Env["arg_2"])
	voiceName := strings.TrimSpace(eagi.Env["arg_3"])

	tts, err := goEagi.NewGoogleTTS(
		"<GoogleSpeechToTextPrivateKey>",
		"/tmp/tts", 
		languageCode, 
		voiceName)
	if err != nil {
		eagi.Verbose(err.Error())
	}

	audioPath, err := tts.GenerateAudio(content)
	if err != nil {
		eagi.Verbose(err.Error())
	}

	_, err = eagi.StreamFile(audioPath, "")
	if err != nil {
		eagi.Verbose(err.Error())
	}
}
```

<br>

### Voz a texto de Google
```go
package main

import (
	"context"
	"fmt"
	"github.com/andrewyang17/goEagi"
)

func main() {
	eagi, err := goEagi.New()
	if err != nil {
		os.Stdout.WriteString(fmt.Sprintf("error: %v", err))
		os.Exit(1)
	}
	
	googleService, err := goEagi.NewGoogleService("<GoogleSpeechToTextPrivateKey>", "<languageCode>", nil)
	if err != nil {
		eagi.Verbose(fmt.Sprintf("error: %v", err))
		os.Exit(1)
	}
	defer googleService.Close()
	
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	bridgeStream := make(chan []byte)

	audioStream := goEagi.StreamAudio(ctx)
	errCh := googleService.StartStreaming(ctx, bridgeStream)
	googleResponseCh := googleService.SpeechToTextResponse(ctx)

	go func(ctx context.Context, eagi *goEagi.Eagi) {
		for {
			select {
			case <-ctx.Done(): return

			case audio := <-audioStream:
				if audio.Error != nil {
					eagi.Verbose(fmt.Sprintf("audio streaming: G error: %v", audio.Error))
					cancel()
					return
				}
				bridgeStream <- audio.Stream
			}
		}
	}(ctx, eagi)
	
	for {
		select {
		case <-ctx.Done(): return
			
		case err := <-errCh:
			eagi.Verbose(fmt.Sprintf("Google speech to text response: G error: %v", err))
			cancel()
			return

		case response := <-googleResponseCh:
			if response.Error != nil {
				eagi.Verbose(fmt.Sprintf("Google speech to text response: G error: %v", response.Error))
				cancel()
				return
			}

			transcription := response.Result.Alternatives[0].Transcript
			isFinal := response.Result.IsFinal

			eagi.Verbose(fmt.Sprintf("IsFinal: %v, Transcription: %v\n", isFinal, transcription))
		}
	}
	
}
```

<br>

### Voz a texto de Microsoft Azure
- Prerrequisito: instale el [SDK de Voz](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/quickstarts/setup-platform?tabs=macos%2Cubuntu%2Cdotnetcli%2Cdotnet%2Cjre%2Cmaven%2Cnodejs%2Cmac%2Cpypi&pivots=programming-language-go)
- Lea cuidadosamente la documentación del SDK de Voz y verifique los requisitos de la plataforma para garantizar la compatibilidad con su servidor Asterisk.
- Si no es posible instalar el SDK de Voz en su servidor Asterisk, puede instalarlo en una máquina diferente y transmitir el audio desde su servidor Asterisk al SDK de Voz.
- Para la voz a texto de Azure, necesita habilitar la bandera `CGO_ENABLED` y compilar el proyecto con la etiqueta `azure`, como se muestra a continuación:
```sh
CGO_ENABLED=1 go build -tags azure main.go
```
```go
package main

import (
	"context"
	"fmt"
	"os"

	"github.com/andrewyang17/goEagi"
)

func main() {
	eagi, err := goEagi.New()
	if err != nil {
		os.Stdout.WriteString(fmt.Sprintf("error: %v", err))
		os.Exit(1)
	}

	azureService, err := goEagi.NewAzureService("<subscriptionKey>", "serviceRegion", "", []string{"...<language_code>"})
	if err != nil {
		eagi.Verbose(fmt.Sprintf("error: %v", err))
		os.Exit(1)
	}
	defer azureService.Close()

	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	bridgeStream := make(chan []byte)

	audioStream := goEagi.StreamAudio(ctx)
	errCh := azureService.StartStreaming(ctx, bridgeStream)
	azureResponseCh := azureService.SpeechToTextResponse(ctx)

	go func(ctx context.Context, eagi *goEagi.Eagi) {
		for {
			select {
			case <-ctx.Done(): return

			case audio := <-audioStream:
				if audio.Error != nil {
					eagi.Verbose(fmt.Sprintf("audio streaming: G error: %v", audio.Error))
					cancel()
					return
				}
				bridgeStream <- audio.Stream
			}
		}
	}(ctx, eagi)
	
	for {
		select {
		case <-ctx.Done(): return
			
		case err := <-errCh:
			eagi.Verbose(fmt.Sprintf("Azure speech to text response: G error: %v", err))
			cancel()
			return

		case response := <-azureResponseCh:
			if response.Error != nil {
				eagi.Verbose(fmt.Sprintf("Azure speech to text response: G error: %v", response.Error))
				cancel()
				return
			}

			if response.Info != "" {
				eagi.Verbose(fmt.Sprintf("Info: %v", response.Info))
				continue
			}

			eagi.Verbose(fmt.Sprintf("IsFinal: %v, Transcription: %v\n", response.IsFinal, response.Transcription))
		}
	}
}
```

<br>

### Vosk

- prerrequisito: ejecutar el servidor vosk
```sh
docker run -d -p 2700:2700 alphacep/kaldi-en:latest
```

```go
package main

import (
	"context"
	"fmt"
	"os"

	"github.com/andrewyang17/goEagi"
)

func main() {
	eagi, err := goEagi.New()
	if err != nil {
		os.Stdout.WriteString(fmt.Sprintf("error: %v", err))
		os.Exit(1)
	}

	//use phraseList to list the valid phrases/words. 
	//notes
	//	* if you use a phrase list, Vosk will only detect these words, ignoring any other word
	//	* some Vosk models doesn't support phrase list (I tested with spanish)
	//  * to disable phrase list, leave phraseList empty
	voskService, err := goEagi.NewVoskService("<voskHost>", "<voskPort>", nil)
	if err != nil {
		eagi.Verbose(fmt.Sprintf("error: %v", err))
		os.Exit(1)
	}
	defer voskService.Close()

	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	bridgeStream := make(chan []byte)
	defer close(bridgeStream)

	audioStream := goEagi.StreamAudio(ctx)
	errCh := voskService.StartStreaming(ctx, bridgeStream)
	voskResponseCh := voskService.SpeechToTextResponse(ctx)

	go func(ctx context.Context, eagi *goEagi.Eagi) {
		for {
			select {
			case <-ctx.Done(): return

			case audio := <-audioStream:
				if audio.Error != nil {
					eagi.Verbose(fmt.Sprintf("audio streaming: G error: %v", audio.Error))
					cancel()
					return
				}
				bridgeStream <- audio.Stream
			}
		}
	}(ctx, eagi)

	for {
		select {
		case <-ctx.Done(): return
			
		case err := <-errCh:
			eagi.Verbose(fmt.Sprintf("Vosk speech to text response: G error: %v", err))
			cancel()
			return

		case response := <-voskResponseCh:
			// you will receive partial data in v.Partial and, if the full text was recognized, you will receive v.Text.
			eagi.Verbose(fmt.Sprintf("Transcription: %v\n", response.Text))
		}
	}
}
```

<br>

## Contribuciones
<a href="https://github.com/andrewyang17/goEagi/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=andrewyang17/goEagi" />
</a>

Hecho con [contrib.rocks](https://contrib.rocks)

¡Las contribuciones son siempre bienvenidas!

<br>

## Licencia
Licencia MIT, consulte [LICENSE](https://github.com/andrewyang17/goEagi/blob/master/LICENSE).

<br>

## Contacto
Andrew Yang - andrewyang177@gmail.com

Enlace del proyecto: [https://github.com/andrewyang17/goEagi](https://github.com/andrewyang17/goEagi)

<br>

## Agradecimientos
Nos gustaría expresar nuestro agradecimiento a los autores y colaboradores de las siguientes bibliotecas de código abierto, 
que se utilizaron en este proyecto:

- [cloud.google.com/go/speech](cloud.google.com/go/speech): Desarrollado por Google
- [github.com/Microsoft/cognitive-services-speech-sdk-go](github.com/Microsoft/cognitive-services-speech-sdk-go): Desarrollado por Microsoft
- [github.com/cryptix/wav](github.com/cryptix/wav): Desarrollado por Henry Cryptix
- [github.com/zaf/agi](github.com/zaf/agi): Desarrollado por Lefteris Zafiris
- [github.com/gorilla/websocket](github.com/gorilla/websocket): Desarrollado por Gorilla
