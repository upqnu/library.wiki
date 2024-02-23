### 주사위 굴리기 통한 클린 코드 구현
  
총 3개의 메서드가 필요하다는 생각이 들었다.  
- 주사위 굴리는 횟수를 입력하는 메서드  
- 주사위가 가지고 있는 숫자의 갯수를 입력하는 메서드 
- 주사위 굴릴 때마다 나오는 숫자가 각각 몇 번씩 나오는지 출력하는 메서드  
  
```java
public class Dice {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int rollingNum = inputRollingNums(sc);
        int diceNum = inputNumsOfDice(sc);
        int[] resultNums = countNums(rollingNum, diceNum);
        for(int i = 0; i<resultNums.length; i++){
            System.out.printf("%d가 나온 횟수는 %d번입니다.\n", i+1, resultNums[i]);
        }
    }

    private static int inputRollingNums(Scanner sc) {
        System.out.print("주사위를 굴릴 수 있는 횟수 : ");
        return sc.nextInt();
    }

    private static int inputNumsOfDice(Scanner sc) {
        System.out.print("주사위가 가지고 있는 숫자의 갯수 : ");
        return sc.nextInt();
    }

    private static int[] countNums(int rollingNum, int diceNum) {
        int[] countNums = new int[diceNum];
        for (int i = 0; i < rollingNum; i++) {
            int rollingResult = (int)(Math.random() * diceNum) + 1;
            countNums[rollingResult-1]++;
        }

        return countNums;
    }
}
```
