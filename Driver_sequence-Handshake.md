# Driver Sequence Handshake

**Introduction**

In Universal Verification Methodology (UVM), The method called Driver Sequence Handshake is a mechanism, where we send the transactions from the sequence to the Driver in the order to provide stimulus to the DUT.Since we know that the whole understanding of different type of transactions is imbided into the sequences and Sequencers are being used as the physical component to execute those Sequences.
A particular Sequence is directed to run on a Sequencer which in turns further breaks down into a series of transaction items and these transaction items are needs to be transferred to the Driver where these transaction items are converted into cycle based signal/pin level transitions.

The Sequencer get the series of the transaction item/sequence_item through the sequence. This transaction items are needs to be transferred to the Driver where these transaction items are converted into cycle based signal/pin level transitions.

The below Fig.1 & fig.2 show the Transaction Exchange flow between the component Having said that, sending a transaction/sequence_item from a Sequencer to a Driver is a 4 step process which is discussed below.

![Untitled Diagram (14)](https://user-images.githubusercontent.com/110412474/198510670-7911c416-19b7-48d4-9507-6929de4a9de3.jpg)
                                              
                                                     Fig.1:Transaction Exchange between Driver Sequencer

![Untitled Diagram (13)](https://user-images.githubusercontent.com/110412474/198509303-ac036ce2-46ac-463b-9fb4-2dda6231b7aa.jpg)
 
                                             Fig.2: Flow of Transactions between Sequencer,Driver and DUT.

* The Driver class contains the TLM port called uvm_seq_item_pull_port is connected to the uvm_seq_item_pull_Export called sequencer Both are connected in the run phase of **UVM_AGENT**. The driver can use the TLM function to get the next item from the Sequencer when it is required
