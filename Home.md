Welcome to the leetcode wiki!

# week1 - session2
Problem 3: Secret Identity
### # Write a function remove_name() to keep Batman's secret identity hidden. The function accepts a list of names people and a string secret_identity and should return the list with any instances of secret_identity removed. The list must be modified in place; you may not create any new lists as part of your solution. Relative order of the remaining elements must be maintained.

### # def remove_name(people, secret_identity):
### #     write = 0
### #     for p in people:
### #         if p != secret_identity:
### #             people[write] = p
### #             write += 1
### #     del people[write:]
### #     return people

### # people = ['Batman', 'Superman', 'Bruce Wayne', 'The Riddler', 'Bruce Wayne']
### # secret_identity = 'Bruce Wayne'
### # print(remove_name(people, secret_identity))


problem4: Count Digits
### # def count_digits(n):
### #     k = 1 
### #     divide = 1
### #     while divide != 0:
### #         divide = n // (10 ** k)
### #         remainder = n % (10 ** k)
### #         n = n - remainder
### #         k += 1
### #     return k-1
### # n = 964
### # print(count_digits(n))

### # n = 0
### # print(count_digits(n))


week2 - session1
problem1 
### # Given two lists of strings artists and set_times of length n, write a function lineup() that maps each artist to their set time.
### # An artist artists[i] has set time set_times[i]. Assume i <= 0 < n and len(artists) == len(set_times).

### # def lineup(artists, set_times):
### #     dict = {}
### #     for i, j in zip(artists, set_times):
### #         dict[i] = j
### #     return dict
### # artists1 = ["Kendrick Lamar", "Chappell Roan", "Mitski", "Rosalia"]
### # set_times1 = ["9:30 PM", "5:00 PM", "2:00 PM", "7:30 PM"]

### # artists2 = []
### # set_times2 = []

### # print(lineup(artists1, set_times1))
### # print(lineup(artists2, set_times2))

week2 - session2
problem1: Most Endangered Species
Imagine you are working on a wildlife conservation database. Write a function named most_endangered() that returns the species with the highest conservation priority based on its population.
The function should take in a list of dictionaries named species_list as a parameter. Each dictionary represents data associated with a species, including its name, habitat, and wild population. The function should return the name of the species with the lowest population.
If there are multiple species with the lowest population, return the species with the lowest index.


problem 4: Prioritizing Endangered Species Observations
In your work with a wildlife conservation database, you have two lists: observed_species and priority_species. The elements of priority_species are distinct, and all elements in priority_species are also in observed_species.
Write a function prioritize_observations() that sorts the elements of observed_species such that the relative ordering of items in observed_species matches that of priority_species. Species that do not appear in priority_species should be placed at the end of observed_species in ascending order.
### # def prioritize_observations(observed_species, priority_species):
### #     lst = []
### #     dic = {}
### #     for o in observed_species:
### #         dic[o] = dic.get(o,0) + 1
### #     for element in priority_species:
### #         if element in dic:
### #             e = [element] * dic[element]
### #             lst.extend(e)
### #             del dic[element]
### #     lst.extend(sorted(dic))
### #     return lst

###         
### # observed_species1 = ["🐯", "🦁", "🦌", "🦁", "🐯", "🐘", "🐍", "🦑", "🐻", "🐯", "🐼"]
### # priority_species1 = ["🐯", "🦌", "🐘", "🦁"]  

### # observed_species2 = ["bluejay", "sparrow", "cardinal", "robin", "crow"]
### # priority_species2 = ["cardinal", "sparrow", "bluejay"]

### # print(prioritize_observations(observed_species1, priority_species1))
### # print(prioritize_observations(observed_species2, priority_species2)) 


### Problem 7: Count Unique Species
### You are given a string ecosystem_data that consists of digits and lowercase English letters. The digits represent the observed counts of various species in a protected ecosystem.
### You will replace every non-digit character with a space. For example, "f123de34g8hi34" will become " 123 34 8 34". Notice that you are left with some species counts that are separated by at least one space: "123", "34", "8", and "34".
### Return the number of unique species counts after performing the replacement operations on ecosystem_data.
### Two species counts are considered different if their decimal representations without any leading zeros are different.

### # def count_unique_species(ecosystem_data):
### #     s = 'abcdefghijklmnopqrstuvwxyz'
### #     ans = set()
### #     for i in ecosystem_data:
### #         if i in s:
### #             ecosystem_data = ecosystem_data.replace(i,' ')
### #     ecosystem = ecosystem_data.split() #split('' )if '   ', so ['123','','34']
### #     for e in ecosystem:
### #         i = 0
### #         while i < len(e) and e[i] == '0':
### #             i += 1
### #         num = e[i:] if e[i:] != '' else '0' 
### #         ans.add(num)
### #     return len(ans)
### # ecosystem_data1 = "f123de34g8hi34"
### # ecosystem_data2 = "species1234forest234"
### # ecosystem_data3 = "x1y01z001"

### # print(count_unique_species(ecosystem_data1))
### # print(count_unique_species(ecosystem_data2))
### # print(count_unique_species(ecosystem_data3))



### #Problem 8: Equivalent Species Pairs
### # def num_equiv_species_pairs(species_pairs):
### #     dic = {}
### #     ans = 0
### #     for a,b in species_pairs:
### #         key = tuple(sorted((a,b)))
### #         ans += dic.get(key,0)
### #         dic[key] = dic.get(key,0) + 1
### #     return ans
###  
### # species_pairs1 = [[1,2],[2,1],[3,4],[5,6]]
### # species_pairs2 = [[1,2],[1,2],[1,1],[1,2],[2,2]]

### # print(num_equiv_species_pairs(species_pairs1))
### # print(num_equiv_species_pairs(species_pairs2))
