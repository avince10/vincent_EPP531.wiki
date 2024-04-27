1. Create a new screen named "LAB_1".

     screen -S Lab_1
2. Create a new directory named "Commandline_Lab".

     return to directory, mkdir Commandline_Lab
3. Change into the directory you just created.

      cd Commandline_Lab
4. Check the contents of the directory.

     ls
5. Make a text file named "Text_1.txt" and write "Welcome to Applied Genome Analytics" into it.

      nano Text_1.txt
     "Welcome to Applied Genome Analytics" in text box
     Crtl q
     y
6. Save the file.

     enter
7. Rename the file to "Myfile_1.txt".

     mv Text_1.txt Myfile_1.txt
8. Export the file from Sphinx to your Local computer.

     
9. Delete the file "Myfile_1.txt".
10. Import the file "Myfile_1.txt" from local to Sphinx.
11. Download the data onto your computer. [Data](https://drive.google.com/drive/folders/16h_3oraFxa86hLOPIledpJvVLznD1qlj?usp=sharing)
12. Import the folder to the current working directory.

      scp -r Data/ avince10@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/avince10/Commandline_Lab
13. count the number of files in the folder.

     cd Data
     ls -l
     total 788
14. Peek into the file named "mgGenes.txt".
    
     less mgGenes.txt
15. Count the number of genes in the file "mgGenes.txt".

     wc mgGenes.txt
       525
16. List the first 10 and last 10 lines of file "mgGenes.txt".

    head mgGenes.txt
    tail mgGenes.txt
     
17. Count the no. of genes on positive strand in "mgGenes.txt".

    grep '+' mgGenes.txt | wc -l
18. Count the no. of genes on negative strand in "mgGenes.txt".

    grep '-' mgGenes.txt | wc -l
19. Compare it to the number of gene.
20. Find the flaw.

    sed -n 250p mgGenes.txt
MG_228 274653 275135 +     dhfR
21. Edit the file "mgGenes.txt". in the text editor and repeat step 17 & 18 and count the number of genes again.
22. Extract the "+" genes excluding the gene names into new file "Plus_genes.txt".

    grep '+' mgGenes.txt > Plus_genes.txt
23. Extract the "-" genes excluding the gene names into new file "Minus_genes.txt".

     grep '-' mgGenes.txt > Minus_genes.txt
24. Count the number of genes again in both the files.
25. Extract line 250 from the file "mgGenes.txt".

    sed -n 250p mgGenes.txt > line250.txt
26. Exit the screen.

    ctrl x