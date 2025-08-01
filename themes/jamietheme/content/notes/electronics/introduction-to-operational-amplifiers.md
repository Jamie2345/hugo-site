+++
Title = 'Introduction to Op Amps'
Date = '2025-07-03'
Tags = ['operational amplifiers']
type = 'note'
+++


# Op Amps

# Non inverting

Vin goes to the 

1 + R2/R1 = Gain

Vin = Vout * R1/(R1+R2)

![[Pasted image 20250703235117.png]]


Op amp will keep the voltage between the positive and negative inputs the same

because the Vout is connected to a potential divider, Vout must increase so that the Vinto the op amp stays the same


# Inverting

Second law of op amps is that the input must draw no current

![[Pasted image 20250703235436.png]]

Input signal is input into the - (inverting input)

other input is grounded

## Making a buffer

If you connect Vout to the negative input to have negative feedback, this will be a buffer


# What would you use to amplify a microphone input signal

you would use an inverting amplfier, because it has 0v into + and -

This virtual ground helps keep the signal clear

![[Pasted image 20250709153257.png]]


Also because when using amplifiers you want Vout to be in the middle of the two rails to maximise the ac range

![[Pasted image 20250709153346.png]]

otherwise you'd get clipping

# References

https://www.youtube.com/watch?v=kqCV-HGJc6A&t=108s