Remove first column
cut -d, -f1 --complement data2.csv > data3.csv

Sorting first column
head -n 1 data3.csv > data4.csv && tail -n +2 data3.csv | sort -t "|" -k 1 >> data4.csv