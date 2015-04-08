### 必须掌握的题目
二叉树前，中，后续 递归，非递归遍历。
图广度优先，深度有限遍历
二分查找，upper_bound , lower_bound

* 找某位置的数。
如未排序数组的中位数或第K大的数。  
两个排序数组的第k大数。 

**子数组问题**

=1=最长公共子序列（LCS）==

=2=最长公共子串==

=3=最长重复子串==

=4=最长不重复子串==

=5=最长回文子串==
http://www.felix021.com/blog/read.php?2040

=6=最长递增子序列（LIS）==

=7=最大子数组和（连续子数组最大和）==

=8=最长连续子序列(仍然可以转化为前缀和问题。)==

=9=Find the subarray which abs(sum) is biggest.(求前缀和数组中，最大和最小值，其差为最大)

=10=Find the subarray which sum equals to zero.
利用hash表，O(n)， 前缀和数组，找两个前缀和相等的位置

=11=Find the subarray which sum is closest to zero.
对前缀和数组进行排序，然后找离最近的两个位置。

=12=环形最大子序列和
因为所有数组总和S不变，所以考虑两种情况，跨循环点（S - minsubarray），不跨循环点（正常求maxsubarray）

=13=Maximum Product Subarray(Leetcode 新题)
