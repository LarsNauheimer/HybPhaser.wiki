**HybPiper Sequence Assembly**

HybPhaser requires the outout files from the HybPiper assembly pipeline.
HybPiper is an easy-to-use assembly pipeline for target capture data and only requires the sequence reads and the taget sequences. 

Detailled instructions on how to use HybPiper are found here in the [HybPiper wiki](https://github.com/mossmatters/HybPiper/wiki).
The publication to read and cite is found here: [HybPiper publication](https://bsapubs.onlinelibrary.wiley.com/doi/full/10.3732/apps.1600016).

You can choose to assemble the supercontigs (exons with available intron sequences) using intronerate.py or the normal assembly (exons only). 
The output of HybPiper is then used in the HybPhaser workflow to detect and phase hybrids. 


