https://blog.codility.com/2011/03/solutions-for-task-equi.html




Task description
This is a demo task.

Write a function:

class Solution { public int solution(int[] A); }

that, given an array A of N integers, returns the smallest positive integer (greater than 0) that does not occur in A.

For example, given A = [1, 3, 6, 4, 1, 2], the function should return 5.

Given A = [1, 2, 3], the function should return 4.

Given A = [−1, −3], the function should return 1.

Assume that:

N is an integer within the range [1..100,000];
each element of array A is an integer within the range [−1,000,000..1,000,000].
Complexity:

expected worst-case time complexity is O(N);
expected worst-case space complexity is O(N), beyond input storage (not counting the storage required for input arguments).


> Detected time complexity: O(N) or O(N * log(N))

    
    public int solution(int[] A) {
        Vector<Integer> box = new Vector<Integer>(); 
        
        Solution solution = new Solution();
        solution.sort(A, 0, A.length - 1);
        
        for(int i=0; i<A.length; i++){
            box.add(A[i]);
        }
        
        boolean isOne = false;
        int result = 1;
        for (int i=0; i < box.size(); i++) {
            if ( box.get(i) == 1) {
                isOne = true;
            }
            if (!isOne && box.get(i) > 1) {
                return 1;        
            }
        	if (box.get(i) < 1) {
        		continue;
        	}
        	if (i == box.size()-1) {
        		result = box.get(box.size()-1) + 1;
        		break;
        	}
        	
            int data = box.get(i);
            int data2 = box.get(i+1);
            
            if (data != data2-1 && data != data2) {
                result = data+1;
                break;
            }
        }
        
        if (result < 0) {
        	result = 1;
        }
        return result;
        
        
    }
    
    
    public static void sort(int[] data, int l, int r){
        int left = l;
        int right = r;
        int pivot = data[(l+r)/2];
        
        do{
            while(data[left] < pivot) left++;
            while(data[right] > pivot) right--;
            if(left <= right){    
                int temp = data[left];
                data[left] = data[right];
                data[right] = temp;
                left++;
                right--;
            }
        }while (left <= right);
       
        if(l < right) sort(data, l, right);
        if(r > left) sort(data, left, r);
    }