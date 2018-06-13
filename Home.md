Just some brainstorming notes here

## Project Goals

- Allow users to vote for something in a simple way using standard browsers

## Non-Goals

- Force users to only vote once

## User Stories

- As a {Voter} I want to {cast} a {vote} on an {Issue} using my smartphone by visiting a URL in my browser
- As a {Voter} I want to be warned if I accidently try to {cast} a {vote} twice (by switching browsers, on the same device).
- As a {Voter} I still want to be able to {cast} a {Vote} twice if I think my vote is more important than others :)
- As a {Voter} I want to be able to enter an {Alias} to vote instead of letting the javascript that is running on the site fingerprint my device
- As a {Ballot Creator} I want to be able to send a `HTTP GET` request to a url path that does not yet exist (which will be the label for a new {Issue}) and register my new {Ballot} that way.
```sh
curl --method GET http://withmy.vote/new-thing-to-vote-for
```
- As a {Ballot Creator} I expect to then fill out a `<input type="textArea">` with basic github-flavoured markdown to add vote candidates (options)
```markdown
[-] Option 1: Pizza
[-] Option 2: Sushi
[-] Option 3: Burgers
```
- As a {Ballot Creator} I expect that I will be able to {cast} my {Vote} when I send a `HTTP GET` request to the newly created/registered {Issue}

## Domain specific things

### Entities

- Voter: a person who wants to {cast} a {Vote} on an {Issue}

```go
// in pkg/app/app.go
type Voter struct {
    Alias string
}
```

- Route: associates a `http.Handler` with a URL path that it will be served on 

```go
// in pkg/app/app.go
type Route struct {
    path string
    handler http.Handler
}
```
- Issue: is the subject matter that many {Voter}s can {cast} their {Vote} on
```go
// in TODO
type Issue struct {
    Candidates []Candidate
    Cast(Vote, Candidate) error
    Retract(Vote, Candidate) error
}
```
- Ballot: the html form with input radio buttons to allow the user to select the option they want to vote on
```go
// in TODO
type Ballot struct {
    markdown string
    html string
}
```

### Functionality

- {cast} a {Vote} on an {Issue}

```go
// in pkg/app/app.go
type Caster interface {
   Cast(Vote, Issue) error
}
```

- TODO retract a vote (there is probably a better for "retract")

```go
type Caster interface {
// in pkg/app/app.go
   Cast(Vote, Issue) error
   Retract(Vote, Issue) error
}
```
### Overview Diagramm

![Overview](https://cip.li/res/withmyvote.png)