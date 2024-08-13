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

type Message struct {
  User    string
  Message string
}

templ Chat() {
  <h2>Chat</h2>
  @chatWindow(nil)
  <form hx-post="/chat" hx-target="#chat">
    <input type="text" name="message" placeholder="Type a message..." required/>
    <button>Send</button>
  </form>
}

templ chatWindow(messages []Message) {
  <hr/>
  <div
    hx-get="/chat"
    hx-trigger="load delay: 1s"
    hx-swap="outerHTML"
  >
    for _, message := range messages {
      <p>{ message.User }: { message.Message }</p>
    }
  </div>
  <hr/>
}
```
* This is a technique called [load polling](https://htmx.org/docs/#load_polling)

