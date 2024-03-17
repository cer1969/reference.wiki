### go work

```bash
go work init ./go-conductor ./test_conductor
```

Crear workspace con carpetas `./go-conductor` y  `./test_conductor`. Genera archivo `go.work`:

```go
go 1.18

use (
./go-conductor
./test_conductor
)

// En este caso permite reemplazar dependecia cuando cambia nombre de directorio
// replace github.com/cer1969/go-conductor v0.0.0-20170116050539-15e572e94dfe => ./conductor
```

### go mod

```powershell
go mod init github.com/cer1969/go-test_conductor
```

Genera archivo `go.mod`:

```go
module github.com/cer1969/go-test_conductor
	  
go 1.18
```

Dependencia dentro del workspace: Se toma de la carpeta `./go-conductor` (no se descarga de github).
`go mod tidy` verifica dependencias y genera/actualiza archivo `go.sum`

```powershell
go get github.com/cer1969/go-conductor

go mod tidy
```

`go.mod` ahora queda:

```go
module github.com/cer1969/go-test_conductor

go 1.18

require github.com/cer1969/go-conductor v0.0.0-20170116050539-15e572e94dfe
```

### go run

```powershell
# Desde carpeta del workspace
go run ./test_conductor/

# Desde carpeta del módulo
go run .
```

### go build

```powershell
# Desde carpeta del workspace
go build -o cxtest.exe github.com/cer1969/go-test_conductor

# Desde carpeta del módulo
go build -o cxtest.exe

# Remover información de debug (reduce tamaño exe). Solo para build de producción
go build -ldflags="-s -w" -o cxtest.exe
```

### Otros comandos

```powershell
# Consultar variables de entorno de go
go env
go env GOCACHE

# Limpiar el cache
go clean -cache
```
