## Leaderboard
* Create `internal/components/leaderboard.templ`
```go
package components

import (
  "sort"
  "strconv"
)

templ Leaderboard(leaderboard map[string]int) {
  <h2>Leaderboard</h2>
  <table>
    <thead>
      <tr>
        <th>Rank</th>
        <th>Player</th>
        <th>Score</th>
      </tr>
    </thead>
    <tbody>
      for i, player := range sortLeaderboard(leaderboard) {
        <tr>
          <td>{ strconv.Itoa(i + 1) }</td>
          <td>{ player }</td>
          <td>{ strconv.Itoa(leaderboard[player]) }</td>
        </tr>
      }
    </tbody>
  </table>
}

func sortLeaderboard(leaderboard map[string]int) []string {
  players := make([]string, 0, len(leaderboard))

  for player := range leaderboard {
    players = append(players, player)
  }

  sort.Slice(players, func(i, j int) bool {
    return leaderboard[players[i]] > leaderboard[players[j]]
  })

  return players
}
```
* Add `leaderboard` to top of `main` function in `cmd/server/main.go`
```go
leaderboard := map[string]int{}
```
* Update `GET /button` in `cmd/server/main.go`
```go
leaderboard[user] = sessionCount + 1
```
* Add `GET /leaderboard` handler in `cmd/server/main.go`
```go
mux.HandleFunc("GET /leaderboard", func(w http.ResponseWriter, r *http.Request) {
  components.Leaderboard(leaderboard).Render(r.Context(), w)
})
```
* Add `div` below `@Hello` call in `internal/components/index.templ`
```go
<div
  hx-get="/leaderboard"
  hx-trigger="load, every 2s"
></div>
```
# Chat
* Create file `internal/components/chat.templ`
```go
package components

import "time"

type Message struct {
  ID      int
  User    string
  Message string
  Time    time.Time
}

templ Chat() {
  <h2>Chat</h2>
  <form
    hx-post="/chat"
    hx-swap="none"
    hx-on::after-request="this.reset()"
  >
    <input type="text" name="message" placeholder="Type a message..." required autocomplete="off"/>
    <button type="submit">Send</button>
  </form>
}

css chatWindowClass() {
  border: 1px solid white;
  padding: 10px;
  margin: 10px 0;
}

templ ChatWindow(messages []Message) {
  <div
    hx-get="/chat"
    hx-vars="{ window: true }"
    hx-trigger="load delay:1s"
    hx-swap="outerHTML"
    class={ chatWindowClass() }
  >
    <ul id="chat">
      for i := len(messages)-1; i >= 0; i-- {
        <p>
          { messages[i].Time.Format("15:04:05") } { messages[i].User }: { messages[i].Message }
        </p>
      }
    </ul>
  </div>
}
```
* This is a technique called [load polling](https://htmx.org/docs/#load_polling)
* Update `internal/components/index.templ` below the button `div`
```go
</div>
@Chat()
@ChatWindow(nil)
```
* Add `chat` slice to `cmd/server/main.go`
* Hope you had fun! :D
# Checkpoint
https://github.com/alexwilkerson/go-htmx-demo/tree/chapter-5
```go
chat := []components.Message{}
```
* Add new handlers for the chat in `cmd/server/main.go`
```go
mux.HandleFunc("GET /chat", func(w http.ResponseWriter, r *http.Request) {
  const chatSize = 10

  window := r.URL.Query().Get("window")

  if window == strings.ToLower("true") {
    if len(chat) > chatSize {
      chat = chat[len(chat)-chatSize:]
    }

    components.ChatWindow(chat).Render(r.Context(), w)
    return
  }

  components.Chat().Render(r.Context(), w)
})

mux.HandleFunc("POST /chat", func(w http.ResponseWriter, r *http.Request) {
  user := sessionManager.GetString(r.Context(), "user")
  message := r.FormValue("message")

  if message == "" {
    return
  }

  chat = append(chat, components.Message{
    User:    user,
    Message: message,
    Time:    time.Now(),
  })
})
```