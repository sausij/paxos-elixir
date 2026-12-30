# Paxos in Elixir

An implementation of the consensus algorithm from Leslie Lamport's *Paxos Made Simple*, written for a university assignment in 2020.

A group of processes agrees on a single value, even if a minority of them crash. Every process is both a proposer and an acceptor.

## How it works

1. **Prepare:** the leader picks a unique ballot number and asks every process to prepare.
2. **Accept:** once a majority reply, it proposes the value from the highest ballot already accepted, or its own if there is none.
3. **Decide:** once a majority accept, it broadcasts the decision.

If a ballot is rejected, the leader retries with a higher number.

**Crash recovery:** each process saves its state to `states/`. Restarting it under the same name restores that state.

**Leader election** is not included. The algorithm assumes an external leader detector, simulated here by sending `:trust` messages.

## Try it

Requires Elixir. Start a shell with `iex paxos.ex`, then run:

```elixir
procs = [:p0, :p1, :p2]
Enum.each(procs, &Paxos.start(&1, procs, self()))

p0 = :global.whereis_name(:p0)
send(p0, {:trust, :p0})
send(p0, {:propose, :hello})

flush()
# {:decide, :hello}, once per process
```

Delete the `states/` folder before starting a new run, or the processes will resume from the last one.

## Test scenarios

`tests.ex` contains scenarios for concurrent ballots, leader crashes and minority crashes. The recovery scenarios are commented out and need to be run by hand in IEx.
