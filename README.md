# Day 6 - Text Processing Part 2

## Author
**Peter Kamanda** | Veterinarian → Data Engineer in Progress
📍 Nairobi, Kenya | ALX DE Program 
🐾 Documenting my journey daily — Linux, Git & real mistakes
🔗 GitHub: github.com/petergetheiba

## What I Learned
- `awk`   — power column processing and data computation
- `sed`   — find, replace and clean data in files
- `tr`    — translate, replace or delete characters
- `paste` — merge two files side by side


## Why These Commands Matter to a Data Engineer
Day 5 taught me to find and filter data.
Day 6 taught me to transform and reshape it.
Together these 8 commands (Days 5 and 6 combined)
make a data engineer capable of processing raw data
entirely in the terminal — before writing a single
line of Python or SQL.

In real data engineering work:
- Raw data arrives inconsistent and messy
- Values like "Dog", "DOG", "dog" all mean the same thing
- Files from Windows systems carry invisible characters that break pipelines
- Data arrives split across multiple files that need merging
These four commands solve all of those problems directly
in the terminal — fast, efficient, no dependencies.

## Commands I Practiced

### awk — Power Column Processing
```bash
awk -F',' '{print $1}' file.csv              # print column 1
awk -F',' 'NR>1 {print $2}' file.csv         # skip header row
awk -F',' '$3=="dog" {print}' file.csv        # filter by value
awk -F',' 'NR>1 && $4>10 {print $2,$4}' file.csv  # filter by condition
awk -F',' '{sum+=$4} END{print sum}' file.csv # sum a column
awk -F',' 'NR>1 {sum+=$4; count++} END{print sum/count}' file.csv # average
```

### sed — Find and Replace
```bash
sed 's/Dog/dog/g' file.csv                   # replace Dog with dog
sed 's/Dog/dog/g' file.csv > new.csv         # save result to new file
sed '1d' file.csv                            # delete header row
sed '/^$/d' file.csv                         # delete empty lines
sed 's/,/|/g' file.csv                       # change delimiter
sed 's/ //g' file.csv                        # remove all spaces
```

### tr — Translate Characters
```bash
tr 'A-Z' 'a-z' < file.csv                   # convert to lowercase
tr 'a-z' 'A-Z' < file.csv                   # convert to uppercase
tr ',' '|' < file.csv                        # replace comma with pipe
tr -d '\r' < file.csv                        # remove Windows line endings
tr -d ' ' < file.csv                         # delete all spaces
tr -s ' ' < file.csv                         # squeeze multiple spaces
```

### paste — Merge Files
```bash
paste file1.csv file2.csv                    # merge side by side
paste -d',' file1.csv file2.csv              # merge with comma delimiter
paste -d'|' file1.csv file2.csv              # merge with pipe delimiter
```

## What I Built
A full veterinary data transformation pipeline using
only terminal commands — no Python, no SQL, just Linux.

### Pipeline Steps:
1. Created a messy raw CSV with inconsistent species values
   (Dog, DOG, dog, CAT, Cat, CAT all in the same column)
2. Used awk to analyse — total animals, total weight,
   average weight, and animals over 10kg
3. Used sed to standardise all species values to lowercase
4. Used tr to convert entire file to lowercase consistently
5. Used tr to remove invisible Windows line endings
6. Created a second file with medical records
7. Used paste to merge patient data with medical records
8. Generated a full transformation report saved to report.txt

## Project Structure
day6-linux/
├── raw_patients.csv      # original messy dataset
├── medical_records.csv   # second file with medical data
├── step1.csv             # after first sed pass
├── step2.csv             # after second sed pass
├── step3.csv             # after third sed pass
├── step4.csv             # after fourth sed pass
├── lowercase.csv         # after tr lowercase conversion
├── clean.csv             # final cleaned dataset
├── merged.csv            # patients merged with medical records
├── report.txt            # transformation report
└── README.md             # documentation
## Key Insight from Today
The most important command I learned today was:
```bash
tr -d '\r' < file.csv
```
When data files move between Windows and Linux systems
they carry invisible carriage return characters (\r)
that silently break pipelines. A pipeline can fail for
hours and the bug is a character you cannot even see.
tr removes it in one command. This is something most
beginners never know until their first production failure.

## The Vet Meets Data Engineering Angle
In my veterinary work I handled patient records where
the same animal species was recorded differently by
different staff members — "Bovine", "bovine", "BOVINE",
"Cattle", "cattle". I spent hours manually standardising
these records before analysis.

Today I automated that exact problem using sed and tr.
Day 5 → Find and filter
grep   → search for patterns
cut    → extract columns
sort   → sort data
uniq   → find duplicates
Day 6 → Transform and reshape
awk    → compute and filter
sed    → find and replace
tr     → translate characters
paste  → merge files
Together → inspect, filter, clean,
standardise, merge and report
on ANY raw dataset
entirely in Linux

## Mistakes I Made & Fixed
| Mistake | What Happened | Fix |
|---|---|---|
| `tr 'A-Z' 'a-z' file.csv` | Error — tr needs redirect | Use `tr 'A-Z' 'a-z' < file.csv` |
| `sed 's/dog/canine/'` without g | Only first occurrence replaced | Always add g flag: `s/dog/canine/g` |
| `awk '$4>10'` without NR>1 | Header row caused errors | Always add NR>1 to skip header |
| `paste file1 file2` different lengths | Misaligned merged data | Check `wc -l` on both files first |


## Days 5 and 6 Combined — The Complete Picture
Day 5 → Find and filter
grep   → search for patterns
cut    → extract columns
sort   → sort data
uniq   → find duplicates
Day 6 → Transform and reshape
awk    → compute and filter
sed    → find and replace
tr     → translate characters
paste  → merge files
Together → inspect, filter, clean,
standardise, merge and report
on ANY raw dataset
entirely in Linux

## Mistakes I Made & Fixed
| Mistake | What Happened | Fix |
|---|---|---|
| `tr 'A-Z' 'a-z' file.csv` | Error — tr needs redirect | Use `tr 'A-Z' 'a-z' < file.csv` |
| `sed 's/dog/canine/'` without g | Only first occurrence replaced | Always add g flag: `s/dog/canine/g` |
| `awk '$4>10'` without NR>1 | Header row caused errors | Always add NR>1 to skip header |
| `paste file1 file2` different lengths | Misaligned merged data | Check `wc -l` on both files first |

## My Background
Veterinarian transitioning into Data Engineering.
BSc Animal Health, Production & Processing — JKUAT.
Currently: ALX Professional Foundations + self-learning Linux.
Documenting my journey daily on TikTok and LinkedIn.
Running a commercial layer farm of 600 ISA Brown hens.What took hours in the clinic now takes one command.
That is what data engineering means to me —
not just processing data, but solving real problems
I have lived with my own hands.
