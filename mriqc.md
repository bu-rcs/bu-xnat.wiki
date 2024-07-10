[MRIQC](https://mriqc.readthedocs.io/en/latest/index.html) is a specialized quality-control software for brain MRI. While the more popular FMRIPrep pipeline is capable of running most functionality of MRIQC, it is mainly geared towards the first step of MRI analysis, preprocessing. The developers (Poldrach lab) felt there was enough demand for a dedicated tool for quality-control only, and therefore spun up MRIQC as a new child-project.

[BOLDQC](https://boldqc.readthedocs.io/en/latest/) on the other hand, is a Harvard replication of MRIQC that is particularly tuned for incorporation into their XNAT ecosystem. This means less advanced features as MRIQC but additional features for XNAT communication. 

BU CNC researchers who are currently interested in quality-control metrics for their MRI data use MRIQC or FMRIPREP. Users will automatically get much of the quality-control output by simply running a full FMRIPrep process and therefore likely never even touch MRIQC. 

It seems from a development standpoint for the BU CNC XNAT2 system, MRIQC is perfectly servacble replacement for BOLDQC in terms of generating the desired output. MRIQC is available as a module on the SCC with examples, input data, and test directory. Please refer to the latest install:

`/share/pkg.8/mriqc/24.0.0 `