# Short Response Questions

1. If you are collaboration with a classmate what is the first thing that each of the team members needs to do? Why is it important to do this step?
Hint:After this step each team member would have diverged from the main branch!

The first thing each team member should do is save and push their work upstream in order for the the other team member to pull and checkout to main.

2. Why do developers use branches?

Developers use branches in order to create lines of code without affectig main.

3. What is git? What is github? How does git and github work together?

Git is a distributed version control system. Githuh is a cloud based service to store, track, merge, and control changes to code. Git and gitbub work together becsause git is the control system in github.

4. What is wrong with the following command sequence? What should be the correct comman sequence?
```
git commit -m "saving work"
git add .
git push
```

The command shown before is mostly correct other than where git commit and git add are located, it should have said:
```
git add .
git commit -m "saving work"
git push
```