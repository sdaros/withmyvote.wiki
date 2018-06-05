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

- Voter

```go
type Voter struct {
    Alias string
}
```
- TODO {A "thing" to vote on}

### Functionality

- vote for {A "thing" to vote on}

```go
type Vote interface {
   Vote(TODO) error
}
```

- TODO retract a vote (there is probably a better for "retract")

```go
type Vote interface {
   Retract(TODO) error
}
```