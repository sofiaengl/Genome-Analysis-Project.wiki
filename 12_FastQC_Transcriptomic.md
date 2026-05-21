## 12_FastQC_Transcriptomic
The aim of this step is to evaluate the quality of the raw transcriptomic reads before further preprocessing and analyses.

The software used was FastQC/0.12.1-Java-17 run on UPPMAX (Pelle cluster).

## Methods
The input data was the raw fastq.gz transcriptomic files for BH and Serum from *Enterococcus faecium* E745: <br>
RNA_BH=/proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/raw/*fastq.gz <br>
RNA_Serum=/proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/raw/*fastq.gz

**Command used: <br>**
fastqc $RNA_BH -o $output_BH <br>
fastqc $RNA_Serum -o $output_Serum

- -o -> specifies output directory

**Output files: <br>**
For BH: <br>
ERR1797972_1_fastqc.html <br>
ERR1797972_1_fastqc.zip <br>
ERR1797972_2_fastqc.html <br>
ERR1797972_2_fastqc.zip <br>

ERR1797973_1_fastqc.html <br>
ERR1797973_1_fastqc.zip <br>
ERR1797973_2_fastqc.html <br>
ERR1797973_2_fastqc.zip <br>

ERR1797974_1_fastqc.html <br>
ERR1797974_1_fastqc.zip <br>
ERR1797974_2_fastqc.html <br> 
ERR1797974_2_fastqc.zip <br>

For Serum: <br>
ERR1797969_1_fastqc.html <br>
ERR1797969_1_fastqc.zip <br>
ERR1797969_2_fastqc.html <br>
ERR1797969_2_fastqc.zip <br>

ERR1797970_1_fastqc.html <br>
ERR1797970_1_fastqc.zip <br>
ERR1797970_2_fastqc.html <br>
ERR1797970_2_fastqc.zip <br>
 
ERR1797971_1_fastqc.html <br>
ERR1797971_1_fastqc.zip <br>
ERR1797971_2_fastqc.html <br> 
ERR1797971_2_fastqc.zip <br>

## ERR1797972_1.fastq.gz <br>
<img width="200" height="338" alt="image" src="https://github.com/user-attachments/assets/01b76e92-fa4d-4afb-8a1b-338885fd908a" />

Per Read Sequence Quality: <br>
<img width="498" height="356" alt="image" src="https://github.com/user-attachments/assets/cbdf8902-f870-4add-867e-e5dbf60f59ff" />

Per tile sequence quality: <br>
<img width="562" height="393" alt="image" src="https://github.com/user-attachments/assets/a6bd7f7e-f98b-4be1-afc1-a09b900465a8" />
- Yellow flagged 

Per base sequence content: <br>
<img width="574" height="392" alt="image" src="https://github.com/user-attachments/assets/6ac3734f-b240-4d61-8426-b1552860667a" />
- Yellow flagged 

Sequence Duplication Levels: <br>
<img width="557" height="398" alt="image" src="https://github.com/user-attachments/assets/a882c67c-3dac-444e-a2c4-38793676776b" />
- Red flagged 

Overrepresented sequences: <br> 
<img width="488" height="316" alt="image" src="https://github.com/user-attachments/assets/aa67bd58-207e-4506-9c0f-df32d0647526" />
- Yellow flagged

Adapter content: <br>
<img width="552" height="397" alt="image" src="https://github.com/user-attachments/assets/bd0a3caf-ca00-448c-88fb-e044715c071d" />
- Yellow flagged 

## ERR1797972_2.fastq.gz
<img width="175" height="313" alt="image" src="https://github.com/user-attachments/assets/a5f5b60d-b8e7-45a2-a9c6-dc03c81d4340" />

Per Base Sequence Quality: <br>
<img width="558" height="398" alt="image" src="https://github.com/user-attachments/assets/95334d40-9a5d-4198-9d2b-c9b50a64a362" />

Per Base Sequence Content: <br>
<img width="568" height="398" alt="image" src="https://github.com/user-attachments/assets/bb1a9502-e8da-442a-aeba-f69fde7e1fa4" />
- Red flagged

Sequence Duplication Levels: <br>
<img width="554" height="398" alt="image" src="https://github.com/user-attachments/assets/5e3ae8e6-0b74-4128-a5f4-4b3f29c9ddb2" />
- Red flagged

Overrepresented sequences: <br>
<img width="544" height="199" alt="image" src="https://github.com/user-attachments/assets/944e84ab-bba1-4b33-93ad-806c991fa938" />
- Yellow flagged

Adapter content: <br>
<img width="548" height="392" alt="image" src="https://github.com/user-attachments/assets/d8dbd003-6286-473e-9a85-d5a4246bec72" />
- Red flagged

## ERR1797973_1.fastq.gz
<img width="179" height="313" alt="image" src="https://github.com/user-attachments/assets/01bc89c0-be15-4008-814f-04481e1780c5" />

Per Base Sequence Quality: <br>
<img width="560" height="397" alt="image" src="https://github.com/user-attachments/assets/a52d3853-c423-474e-a1ef-c78d4d7a6b0c" />

Per Tile Sequence Quality: <br>
<img width="562" height="396" alt="image" src="https://github.com/user-attachments/assets/07870692-cae0-46db-bf58-327e30af0219" />
- Yellow flagged

Per Base Sequence Content: <br>
<img width="565" height="396" alt="image" src="https://github.com/user-attachments/assets/1adb24ef-9027-4613-acdb-36b2b0493e7d" />
- Yellow flagged

Sequence Duplication Levels: <br>
<img width="553" height="396" alt="image" src="https://github.com/user-attachments/assets/11fd9666-a1a7-4beb-8354-2a56f0edf6d7" />
- Red flagged

Overrepresented sequences: <br>
<img width="542" height="422" alt="image" src="https://github.com/user-attachments/assets/a6789594-5319-4a90-91c5-69a33fbd9c6a" />
- Yellow flagged

Apapter Content: <br>
<img width="553" height="395" alt="image" src="https://github.com/user-attachments/assets/b4f04354-f5bd-435a-8df1-64183cb1b77a" />
- Red flagged

## ERR1797973_2.fastq.gz
<img width="197" height="342" alt="image" src="https://github.com/user-attachments/assets/76dd23a3-f8fd-4756-8db3-b2c1609d0642" />

Per Base Sequence Quality: <br>
<img width="563" height="395" alt="image" src="https://github.com/user-attachments/assets/27c16d25-2013-4bc8-923c-0d5100c7fbf1" />

Per Base Sequence Content: <br>
<img width="569" height="395" alt="image" src="https://github.com/user-attachments/assets/23082dd5-8a50-41c1-b579-78edba4a79f5" />
- Red flagged

Sequence duplication levels: <br>
<img width="557" height="397" alt="image" src="https://github.com/user-attachments/assets/42188841-4efb-480c-81aa-3a288133cd94" />
- Red flagged

Overrepresented Sequences: <br>
<img width="545" height="219" alt="image" src="https://github.com/user-attachments/assets/b205dabd-201d-4d5f-b7b5-0abbd323bd45" />
- Yellow flagged

Adapter content: <br>
<img width="549" height="400" alt="image" src="https://github.com/user-attachments/assets/7c892c8e-2cc8-4261-a04a-424149fcdac9" />
- Red flagged

## ERR1797974_1.fastq.gz
<img width="200" height="340" alt="image" src="https://github.com/user-attachments/assets/3b4ea0c9-ac12-4c6b-9f48-aed223a802dc" />

Per Base Sequence Quality: <br>
<img width="560" height="394" alt="image" src="https://github.com/user-attachments/assets/3d5503b7-b6e2-4905-b446-fb1e6bcca317" />

Per Tile Sequence Quality: <br>
<img width="570" height="398" alt="image" src="https://github.com/user-attachments/assets/988ba696-d994-4189-8cb8-9a58a13c4613" />
- Yellow flagged

Per Base Sequence Content: <br>
<img width="566" height="398" alt="image" src="https://github.com/user-attachments/assets/520429e9-a3cd-4931-a98c-c068543e3411" />
- Yellow flagged

Sequence duplication levels: <br>
<img width="552" height="396" alt="image" src="https://github.com/user-attachments/assets/2079e772-f5cf-42ed-ba91-2db6bcf68c0f" />
- Red flagged

Overrepresented Sequences: <br>
<img width="543" height="240" alt="image" src="https://github.com/user-attachments/assets/d689506d-455c-40ca-9e98-12c478485b0b" />
- Yellow flagged

Adapter Content: <br>
<img width="550" height="394" alt="image" src="https://github.com/user-attachments/assets/b9f996e1-190e-418a-b133-e1686f05f3d4" />
- Red flagged

## ERR1797974_2.fastq.gz
<img width="197" height="340" alt="image" src="https://github.com/user-attachments/assets/f61705ee-92a9-4a69-9e73-8dedb718f55b" />

Per Base Sequence Quality: <br>
<img width="569" height="392" alt="image" src="https://github.com/user-attachments/assets/3aa84db9-ac21-45ff-9c7d-a05e624f153c" />

Per Base Sequence Content: <br>
<img width="563" height="396" alt="image" src="https://github.com/user-attachments/assets/a0ddf2e1-f23b-4986-a9f4-081b4883df8a" />
- Red flagged

Sequence Duplication Levels: <br>
<img width="551" height="401" alt="image" src="https://github.com/user-attachments/assets/eee36c8d-5c9d-41f4-b3f8-3ef30476e441" />
- Red flagged

Overrepresented Sequences: <br>
<img width="489" height="189" alt="image" src="https://github.com/user-attachments/assets/50405a83-74fa-4ca7-b732-58e61e5a8a51" />
- Yellow flagged

Adapter Sequences: <br>
<img width="551" height="398" alt="image" src="https://github.com/user-attachments/assets/8f5ef9ba-bc88-464c-a8f9-743f82be65b6" />
- Red flagged

## Serum or BH:

## ERR1797969_1.fastq.gz
<img width="200" height="344" alt="image" src="https://github.com/user-attachments/assets/405c4e52-4841-439d-bed2-873e34cee47b" />

Per Base Sequence Quality: <br>
<img width="565" height="396" alt="image" src="https://github.com/user-attachments/assets/28771ee2-8176-4394-9e4d-6a488bc1a9c2" />

Per Tile Sequence Quality: <br>
<img width="575" height="392" alt="image" src="https://github.com/user-attachments/assets/039a07b8-b66f-45af-9e73-a611dfbd63ff" />
- Yellow flagged

Per Base Sequence Content: <br>
<img width="575" height="398" alt="image" src="https://github.com/user-attachments/assets/700b6ebd-3199-48a8-826c-26a99b7f9a32" />
- Red flagged

Per Sequence GC Content: <br>
<img width="555" height="404" alt="image" src="https://github.com/user-attachments/assets/8a3abf3c-d54c-492c-b987-560e6009f984" />
- Red flagged

Sequence Duplication Levels: <br>
<img width="556" height="397" alt="image" src="https://github.com/user-attachments/assets/615b7116-9a12-46d3-a16d-a06dbd77ead4" />
- Red flagged

Overrepresented Sequences: <br>
<img width="273" height="383" alt="image" src="https://github.com/user-attachments/assets/d5e265f2-2530-465d-82cb-a02d3360c985" />
- Red flagged 

Adapter Content: <br>
<img width="550" height="400" alt="image" src="https://github.com/user-attachments/assets/8bab4db7-a71c-46f0-be9b-d7b08f809095" />
- Red flagged

## ERR1797969_2.fastq.gz
<img width="193" height="340" alt="image" src="https://github.com/user-attachments/assets/326ddfa6-b897-4b5f-a135-318a4f9492ea" />

Per Base Sequence Quality: <br>
<img width="560" height="392" alt="image" src="https://github.com/user-attachments/assets/45848531-8164-4df9-8b6f-069aa3762735" />

Per Base Sequence Content: <br>
<img width="573" height="397" alt="image" src="https://github.com/user-attachments/assets/df76c46a-bf8f-4984-95fa-bd816b6b4fd1" />
- Red flagged

Per Sequence GC Content: <br>
<img width="563" height="404" alt="image" src="https://github.com/user-attachments/assets/378ed828-f538-461c-a0a1-de7dd36adee3" />
- Red flagged

Sequence Duplication Levels: <br>
<img width="554" height="399" alt="image" src="https://github.com/user-attachments/assets/f55bfb2e-8460-47c9-8bed-a51c03e00e6e" />
- Red flagged

Overrepresented Sequences: <br>
<img width="245" height="491" alt="image" src="https://github.com/user-attachments/assets/4522de69-815c-44ba-8367-e4be0c5994f8" />
- Red flagged

Adapter Content: <br>
<img width="554" height="398" alt="image" src="https://github.com/user-attachments/assets/1413c4b2-355b-4575-b617-7fdec88f4253" />
- Red flagged

## ERR1797970_1.fastq.gz
<img width="197" height="344" alt="image" src="https://github.com/user-attachments/assets/3353ea49-8459-4a0e-9270-f7cb7702cc25" />

Per Base Sequence Quality: <br>
<img width="565" height="395" alt="image" src="https://github.com/user-attachments/assets/6b2d6fcd-ad85-4b0f-8935-b9d73f71af71" />

Per Tile Sequence Quality: <br>
<img width="573" height="397" alt="image" src="https://github.com/user-attachments/assets/22d715ac-4baf-49a2-85f7-46ab5b53b061" />
- Yellow flagged

Per Base Sequence Content: <br>
<img width="577" height="401" alt="image" src="https://github.com/user-attachments/assets/6fb3b894-3360-48f2-ab4e-f10625535ada" />
- Red flagged

Per Sequence GC Content: <br>
<img width="554" height="395" alt="image" src="https://github.com/user-attachments/assets/5a79fd47-cae0-44c7-b225-7c6765ce9c83" />
- Red flagged

Sequence Duplication Levels: <br>
<img width="556" height="401" alt="image" src="https://github.com/user-attachments/assets/8e0e4250-3fbe-4c72-9c91-a2f833b81dc7" />
- Red flagged

Overrepresented Sequences: <br>
<img width="271" height="432" alt="image" src="https://github.com/user-attachments/assets/03bcb103-cbd8-4e58-aa3b-f387363d7582" />
- Red flagged

Adapter Content: <br>
<img width="560" height="398" alt="image" src="https://github.com/user-attachments/assets/5adf015e-1647-4648-8ded-b73c202d59e9" />
- Red flagged

## ERR1797970_2.fastq.gz
<img width="199" height="343" alt="image" src="https://github.com/user-attachments/assets/40a96662-04d4-4a4f-b0c2-a18e07657e1f" />

Per Base Sequence Quality: <br>
<img width="566" height="397" alt="image" src="https://github.com/user-attachments/assets/45c74691-3d0e-4fe4-b387-fad8bc75d99e" />

Per Base Sequence Content: <br>
<img width="572" height="396" alt="image" src="https://github.com/user-attachments/assets/290ad4eb-0e29-49da-9a4b-6bff28a14310" />
- Red flagged

Per Sequence GC Content: <br>
<img width="552" height="403" alt="image" src="https://github.com/user-attachments/assets/9a801631-2e6d-45c7-bc3a-4fa1a85d41a8" />
- Red flagged

Sequence Duplication Levels: <br>
<img width="554" height="395" alt="image" src="https://github.com/user-attachments/assets/1a731629-96a5-4906-b66a-631fa99a8d82" />
- Red flagged

Overrepresented Sequences: <br>
<img width="254" height="482" alt="image" src="https://github.com/user-attachments/assets/4ed7a690-ddb0-40e3-8028-4880fff7ef9a" />
- Red flagged

Adapter Content: <br>
<img width="575" height="412" alt="image" src="https://github.com/user-attachments/assets/fa5ed5c7-f072-4747-8175-f35bbfca86bf" />
- Red flagged

## ERR1797971_1.fastq.gz
<img width="194" height="342" alt="image" src="https://github.com/user-attachments/assets/daf57355-b72c-4232-b901-b26c0cc4e3cb" />

Per Base Sequence Quality: <br>
<img width="571" height="403" alt="image" src="https://github.com/user-attachments/assets/744564e3-a320-4c33-b7b0-8696c13dca33" />

Per Tile Sequence Quality: <br>
<img width="569" height="396" alt="image" src="https://github.com/user-attachments/assets/59361967-3a50-4eda-9f9e-efab39812e09" />
- Yellow flagged

Per Base Sequence Content: <br>
<img width="572" height="398" alt="image" src="https://github.com/user-attachments/assets/f054ef2a-3562-4ac6-8e8d-39b0e548e413" />
- Red flagged

Per Sequence GC Content: <br>
<img width="548" height="399" alt="image" src="https://github.com/user-attachments/assets/0f9acb64-2672-46a1-a8d8-c4ccd707e18c" />
- Red flagged

Sequence Duplication Levels: <br>
<img width="555" height="397" alt="image" src="https://github.com/user-attachments/assets/aa268125-3d71-46bb-8991-cac93f7690e9" />
- Red flagged

Overrepresented Sequences: <br>
<img width="277" height="483" alt="image" src="https://github.com/user-attachments/assets/285e227f-ca4a-453a-b110-2afeebf00ca1" />
- Red flagged

Adapter Content: <br>
<img width="619" height="444" alt="image" src="https://github.com/user-attachments/assets/667de526-0374-4e38-8029-1030f1272f15" />
- Red flagged

## ERR1797971_2.fastq.gz
<img width="203" height="341" alt="image" src="https://github.com/user-attachments/assets/68d42b37-9b35-40aa-9430-fc0de253fc32" />

Per Base Sequence Quality: <br>
<img width="570" height="395" alt="image" src="https://github.com/user-attachments/assets/0ff299f6-fe65-4391-ab0f-d2dba64d2160" />

Per Base Sequence Content: <br>
<img width="573" height="394" alt="image" src="https://github.com/user-attachments/assets/0f25574f-dd48-419d-a17e-31b701972fd0" />
- Red flagged

Per Sequence GC Content: <br>
<img width="556" height="403" alt="image" src="https://github.com/user-attachments/assets/fe18d61b-19c8-4e3e-a4e6-596e5583fa3e" />
- Red flagged

Sequence Duplication Levels: <br>
<img width="560" height="398" alt="image" src="https://github.com/user-attachments/assets/45d7103b-16c5-4cd7-b90f-d4fbe071129e" />
- Red flagged

Overrepresented Sequences: <br>
<img width="245" height="496" alt="image" src="https://github.com/user-attachments/assets/6588bcd1-6be0-4ea1-b979-3f059a324674" />
- Red flagged

Adapter Content: <br>
<img width="570" height="412" alt="image" src="https://github.com/user-attachments/assets/169b9a01-b6ac-49c6-bc70-df7c8a142837" />
- Red flagged

## Discussion
I will continue by trimming this data to remove eg. adapter content. See 13_Trimmomatic_Transcriptomic in wiki for the trimming process and 14_FastQC_Transcriptomic_Trimmed in wiki for the evaluation of the sequences after trimming.