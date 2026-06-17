Programming Assignment 9:  Hamming Codes


/******************************************************************************
 *  Approximate number of hours to complete this assignment
 ******************************************************************************/

Number of hours: 8



/******************************************************************************
 *  Which simulator did you use to develop your TOY programs?
 *  TOY.java or Visual X-TOY 7.1 (the toy.jar)?
 ******************************************************************************/

TOY.java mostly, though I did play around with the X-TOY 7.1 in the beginning.


/******************************************************************************
 *  Use the the table below to help your design of encode.toy.  This will help
 *  you think about how you plan to use and/or re-use the Toy registers as you
 *  implement these Toy programs. Describe what, if anything, you use each of the
 *  registers for in encode.toy.
 ******************************************************************************/
Register:              Purpose:
-------------------------------------------------------------------------------
R[1]: m1               message bit 1 ('index' matches bit number)
R[2]: m2               message bit 2
R[3]: m3               message bit 3
R[4]: m4               message bit 4
R[5]: p1               parity bit 1 (m1 XOR m2 XOR m4)
R[6]: p2               parity bit 2 (m1 XOR m3 XOR m4)
R[7]: p3               parity bit 3 (m2 XOR m3 XOR m4)
R[8]:                  directs FFFF
R[9]:                  helps check for FFFF
R[A]:                  StdOut addr
R[B]:
R[C]:
R[D]:
R[E]:
R[F]:


/******************************************************************************
 *  Use the the table below to help your design of decode.toy.  This will help
 *  you think about how you plan to use and/or re-use the Toy registers as you
 *  implement these Toy programs. Describe what, if anything, you use each of the
 *  registers for in decode.toy.
 ******************************************************************************/
Register:              Purpose:
-------------------------------------------------------------------------------
R[1]: m1               message bit 1 (first as StdIn and then corrected StdOut)
R[2]: m2               message bit 2 (same as above)
R[3]: m3               message bit 3 (same as above)
R[4]: m4               message bit 4 (same as above)
R[5]: p1               parity bit 1
R[6]: p2               parity bit 2
R[7]: p3               parity bit 3
R[8]:                  parity check 1 (p1 ^ m1 ^ m2 ^ m4)
R[9]:                  parity check 2 (p2 ^ m1 ^ m3 ^ m4)
R[A]:                  parity check 3 (p3 ^ m3 ^ m2 ^ m4)
R[B]:                  stores sums of and compares parity results
R[C]:                  flips and helps check FFFF
R[D]:                  checks pairs of failure checks
R[E]:                  checks if all three failed
R[F]:


/******************************************************************************
 *  Did you encounter any serious problems? If so, please describe.
 ******************************************************************************/
 
Yes or no? No.

  
 
 
/******************************************************************************
 *  Write any other comments here.
 ******************************************************************************/
