**第一步： 编写任务实现**，如下代码

```java 
public class ArraySumComputeTask implements BeeTask<Integer> {
    private final int[] numbers;

    ArraySumComputeTask(int[] numbers) {
        this.numbers = numbers;
    }

    int[] getArray() {
        return numbers;
    }

    //task core method
    public Integer call() {
        int sum = 0;
        for (int i : numbers) sum += i;

        return sum;
    }
}

```

**第二步：编写拆分与聚合实现类**

```java 
public class ArraySumJoinOperator implements BeeTaskJoinOperator<Integer> {

    //if the length of array is greater than 10,split it to two parts and create two sub tasks based on them
    public List<BeeTask<Integer>> split(BeeTask task) {
        try {
            int[] array = ((ArraySumComputeTask) task).getArray();
            int arrayLen = array.length;

            if (arrayLen > 10) {//length is greater than 10
                //1: create two sub arrays
                int len1 = arrayLen / 2;
                int len2 = arrayLen - len1;
                int[] array1 = new int[len1];
                int[] array2 = new int[len2];

                //2: copy value from parent array
                for (int i = 0; i < len1; i++)
                    array1[i] = array[i];
                for (int i = 0; i < len2; i++)
                    array2[i] = array[i + len1];

                //3: create two sub tasks and add them to a list
                List<BeeTask<Integer>> subTaskList = new ArrayList<>(2);
                subTaskList.add(new ArraySumComputeTask(array1));
                subTaskList.add(new ArraySumComputeTask(array2));

                //4: return sub task list(bound to parent task)
                return subTaskList;
            }
        } catch (Exception e) {
            e.printStackTrace();
        }

        return null;//return null,the parameter task will be executed in pool
    }

    //sum the computed value from children tasks
    public Integer join(List<BeeTaskHandle<Integer>> children) {
        int sum = 0;
        for (BeeTaskHandle<Integer> handle : children) {
            try {
                sum += handle.get();
            } catch (Exception e) {
            }
        }
        return sum;
    }
}

```

**第三步：编写测试代码**

```java 
public class ArraySumComputeTest{
    public static void main(String[] args) throws Exception {
        ArraySumComputeTest test = new ArraySumComputeTest();
        test.test();
    }

    public void test() throws Exception {
        //1: create task pool
        BeeTaskServiceConfig config = new BeeTaskServiceConfig();
        config.setWorkInDaemon(true);
        config.setMaxWorkerSize(10);
        BeeTaskService service = new BeeTaskService(config);

        //2: create an integer array
        int sum = 0;
        int count = 100;
        int[] numbers = new int[count];
        for (int i = 0; i < count; i++) {
            numbers[i] = i;
            sum += numbers[i];
        }

        //3: create the summary task with the array
        ArraySumComputeTask task = new ArraySumComputeTask(numbers);
        //4: submit the task to pool as once task
        BeeTaskHandle<Integer> onceHandle = service.submit(task);
        //5: submit the task to pool as join task
        BeeTaskHandle<Integer> joinHandle = service.submit(task, new ArraySumJoinOperator());
        //6: get the value from handle
        int onceSum = onceHandle.get();
        int joinSum = joinHandle.get();

        //7: check result
        if (sum != onceSum) TestUtil.assertError("Once expect:%s,actual value:%s", sum, onceSum);
        if (sum != joinSum) TestUtil.assertError("Join expect:%s,actual value:%s", sum, joinSum);

        System.out.println("Success,Join Result["+joinSum+"]is right!");
    }
}

```

**第四步：执行测试代码**

![图片](https://github.com/Chris2018998/stone/assets/32663325/c7196b32-b56e-4749-b8e5-0b2b9eeebcff)


