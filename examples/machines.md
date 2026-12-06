# Example state machines

## Traffic light

A traffic light shows green, then yellow, then red, and then green again. A timer moves it from each light to the next. It starts on green and never stops.

## Coin-operated turnstile

A turnstile at a subway entrance starts out locked. Putting a coin in unlocks it. Pushing on a locked turnstile does nothing, and it stays locked. Once it is unlocked, a person can push through, and the turnstile locks again behind them. Putting another coin into an unlocked turnstile does nothing, and it stays unlocked.

## Lockable door

A door can be open, closed, or locked, and it starts out closed. You can open a closed door and close an open one. You can lock a door only when it is closed. A locked door has to be unlocked first, which leaves it closed, before anyone can open it.

## Binary number divisible by three

This machine reads a binary number one bit at a time, starting from the most significant bit, and decides whether the number is divisible by three. It remembers only the remainder of what it has read so far when divided by three, so it has three states: remainder 0, remainder 1, and remainder 2. It starts at remainder 0.

Reading a bit doubles the number so far and adds the bit, so the new remainder is twice the old remainder plus the bit, divided by three. From remainder 0, a 0 keeps it at 0 and a 1 moves it to 1. From remainder 1, a 0 moves it to 2 and a 1 moves it back to 0. From remainder 2, a 0 moves it to 1 and a 1 keeps it at 2.

When the input runs out, the number is divisible by three if the machine is at remainder 0.

## TCP connection

RFC 793 describes the life of a TCP connection as a state machine. A connection starts CLOSED.

From CLOSED, a server does a passive open and goes to LISTEN, waiting for someone to connect. A client does an active open instead: it sends a SYN and goes to SYN-SENT.

A listening server that receives a SYN replies with its own SYN and an ACK, and goes to SYN-RECEIVED. A listening server can also decide to send data, which sends a SYN and moves it to SYN-SENT. Closing a listening server returns it to CLOSED.

In SYN-SENT, receiving a SYN and an ACK together means the other side agreed: the connection sends an ACK and becomes ESTABLISHED. If only a SYN arrives, both sides opened at once, so it sends an ACK and moves to SYN-RECEIVED. Closing from SYN-SENT returns to CLOSED.

In SYN-RECEIVED, receiving the ACK for its SYN makes the connection ESTABLISHED. Receiving a reset sends it back to LISTEN. Closing from SYN-RECEIVED sends a FIN and moves to FIN-WAIT-1.

An ESTABLISHED connection is where data flows. It ends in one of two ways. If this side closes first, it sends a FIN and goes to FIN-WAIT-1. If the other side's FIN arrives first, this side acknowledges it and goes to CLOSE-WAIT.

In FIN-WAIT-1, an ACK of our FIN moves to FIN-WAIT-2, where we wait for the other side to finish. If the other side's FIN arrives before that ACK, we acknowledge it and move to CLOSING. From FIN-WAIT-2, the other side's FIN is acknowledged and the connection moves to TIME-WAIT. From CLOSING, the ACK of our FIN also moves it to TIME-WAIT.

In CLOSE-WAIT, the other side is done but this side may still send. When this side closes, it sends a FIN and goes to LAST-ACK. The ACK of that FIN returns the connection to CLOSED.

TIME-WAIT waits twice the maximum segment lifetime, so that stray packets from this connection die out, and then the connection returns to CLOSED.
