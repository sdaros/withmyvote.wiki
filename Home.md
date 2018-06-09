Just some brainstorming notes here

## Project Goals

- Allow users to vote for something in a simple way using standard browsers

## Non-Goals

- Force users to only vote once

## User Stories

- As a {Voter} I want to {vote} on {A "thing" to vote on} using my smartphone by visiting a URL in my browser
- As a {Voter} I want to be warned if I accidently try to {vote} twice (by switching browsers, on the same device).
- As a {Voter} I still want to be able to {vote} twice if I think my vote is more important than others :)
- As a {Voter} I want to be able to enter an {Alias} to vote instead of letting the javascript that is running on the site fingerprint my device


## Domain specific things

### Entities

- Voter: a person who wants to vote on {A "thing" to vote on}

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

- TODO {A "thing" to vote on}

### Functionality

- vote for {A "thing" to vote on}

```go
// in pkg/app/app.go
// it would be more idiomatic in go to call this interface
// a "Voter" instead of a "Vote". But that's obviously
// confusing here. I'm not sure what else to call it
type Vote interface {
   Vote(TODO) error
}
```

- TODO retract a vote (there is probably a better for "retract")

```go
type Vote interface {
// in pkg/app/app.go
   Retract(TODO) error
}
```