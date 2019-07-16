

```class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        if(nums == null || nums.length < 3) return new ArrayList<List<Integer>>();
        HashSet<List<Integer>> set = new HashSet<List<Integer>>();//可能会有重复
        Arrays.sort(nums);//一定要先排序，平均时间复杂度为O(nlogn)
        for(int i = 0; i < nums.length; i++) {
            int j = i + 1;//i+1~len-1
            int k = nums.length - 1;
            while(j < k) {
                if(nums[i] + nums[j] + nums[k] == 0) {
                    List<Integer> tmp = new ArrayList<Integer>();
                    tmp.add(nums[i]);
                    tmp.add(nums[j]);
                    tmp.add(nums[k]);
                    set.add(tmp);
                    while(j < k && nums[j] == nums[j+1]) {//j和j+1的数相等，直接j++
                        j++;
                    }
                    while(j < k && nums[k] == nums[k-1]) {//k和k-1的数相等，直接k--
                        k--;
                    }
                    j++;
                    k--;
                } else if(nums[i] + nums[j] + nums[k] < 0){
                    j++;
                } else {
                    k--;
                }
            }
        }
        return new ArrayList<>(set);
    }
}