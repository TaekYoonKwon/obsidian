Siamese Network (sometimes referred to as Twin Network), takes two inputs. **Each input is processed by an identical subnetwork**, which transforms the inputs into another space. Then the output from each input can be processed by a function, such as *contrastive loss function* to evaluate the similarity across the two inputs.

A common application of Siamese Network is face verification, signature verification etc, where you are trying to tell whether two inputs are the same or different visually. 

![[Pasted image 20261014160718.png]]