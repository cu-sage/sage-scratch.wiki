# Introduction

The motivations behind this project are to include Computational thinking and Parson’s Programming puzzles with visual progress for assessment in SAGE (Bender, 2015) and improve students’ understanding of computational thinking (Barr & Stephenson, 2011) concepts via personalized feedback on how they perform on Parson’s puzzles.

# Concept of Parsons

Parson’s puzzles empowers teachers/authors to impart gameful interactive learning to students. Not just designing, we ensure students get real time feedback with every move they make. Students are guided towards the solution, rather than rote-learning. Each puzzle is a complete solution in itself and teaches the student a concept. Such puzzles expose students to short pieces of code that help students construct the logical order of statements for any Parson coding puzzle. Parson’s puzzles are built on the idea of a drag and drop concept where a student puts the block with the code piece in logical order by dragging and dropping at the correct order. A family of code is given where lines of code are provided and the goal of the students is to reach the final correct solution by sorting and possibly selecting the correct code lines. This reduces the cognitive load for the student as the code is already present and  leads to active learning rather than a passive learning. 
					
In recent times, there has been a debate on how much importance should the teacher give on extrinsic factors like giving bonus points and badges to students who perform better versus just showing the final marks straight. We propose that such extrinsic motivational factors help the students to actively learn the concept and not rote-learn the concept. Further, if students have intrinsic motivation for coding puzzles as a hobby, then the amalgamation of intrinsic and extrinsic factors will lead to computational gameful thinking abilities in the students. Further, sprites and gameful moves can be included to engage the students.

# Objectives

This document will describe the work completed for the SAGE Assessment: Parsons’ Programming project. The objective of this project are to:
Provide capabilities to author/teachers to create Parson’s puzzle using the Design mode
Provision to enter problem statement and hints for students to solve the Parson’s puzzle
The teacher should also be able to configure points for each block which help in assessing the final score for Parson's puzzles
For interactive and guided learning, scores should be dynamic and guide students towards the right solution.
Students should be able to solve Parson's puzzles and try achieving high scores.
Further to aid students learning, they can use the hint provided by teachers. Also, to enable communication, the student can record their feedback about the experience of solving the puzzle.

#Sage Parsons

Sage’s Parsons
Our implementation of Parson’s uses the traditional Parsons and builds upon it to provide a gameful learning experience. The student uses the directed blocks as decided by the author from the Parson’s palette. The score against each block plays significant role in deciding the final score of the students. Also, we ensure every move of student is captured and with every move, we provide insightful feedback and guide student towards the solution. 