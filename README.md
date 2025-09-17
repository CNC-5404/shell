# shell
echo "enter a number"
read a 
echo "multiplication table of $a is"
for (( i=1; i <= 10; i++ ))
do
echo "$i" "x"$a = $((a*i)) 
done
