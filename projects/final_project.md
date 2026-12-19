---
layout: project
type: project
image: img/Manoa Forums/landingPage.png
title: "Manoa Forums - Final Project"
date: 2026
published: true
labels:
  - Software Engineering
  - React
  - Prisma
  - PostgreSQL
summary: "I worked in a group to create a forum for students and faculty in University of Hawaii at Manoa."
---

<img class="img-fluid" src="../img/Manoa Forums/forumsPage.png">

## Project Overview
The aim of this project was to provide a forum specifically for University of Hawaii at Manoa students and faculty. Each post would have your typical forum functions with comments, image attachments, and flairs. Using user profiles, you would be able to see the credentials of a user who makes a post or comments under a post and be able to quickly see whether or not the information they provide is reliable, making the forums more specialized specifically for UHM like how StackOverflow is for anyone who codes.

## My Contributions
This project was handled by a team of 4, Ethan Batin, Tyler Gabrial Lasquero, Raphael Rios, and myself. I handled the following issues:
- Forum post functionalities
  - Edit and delete functions
  - Styled buttons
- Admin functions
  - Admins could edit and delete any forum post
  - Only admins could edit and delete comments and replies
- Various styling and cleanup
  - Gave the edit comment function a button, allowed the edit comment form pop-up render beneath the delete and reply button
  - Gave the edit comment a cancel button
  - Styled the various buttons for above functionalities
  - Merged all comment functions into one clean file to clean up imports and apply specific stylings

Below are some examples of what I coded:

Below is a code snippet of the delete post function
```
  const isAdmin = user.role === Role.ADMIN; 
  const result = await prisma.$transaction(async (transaction) => {
    const post = await transaction.post.findFirst({
      where: {
        id: postId,
        ...(isAdmin ? {} : { authorId: user.id }),
      },
      select: { id: true },
    });
    if (!post) return 0;
```
Above is a check to see if you the user has the role ADMIN, this would later be used to allow only admins to delete any post they would like and allow normal users to only delete posts they themselves have created, seen here:
```
    await transaction.comment.deleteMany({ where: { postId } });
    await transaction.vote.deleteMany({ where: { postId } });
    await transaction.postAttachment.deleteMany({ where: { postId } });
    const deleted = await transaction.post.deleteMany({
      where: {
        id: postId,
        ...(isAdmin ? {} : { authorId: user.id }),
      },
    });
    return deleted.count;
  });
```

## What I Learned
From this project I learned a lot about app development and database actions, a lot of functions are very similar and some things just need to be changed around. For example after creating the post deletion function, I used that as a basis for the comment delete function. I also learned that during a project where things are constantly being changed and edited, your local branch can quickly fall behind the main in terms of most recent version. That can cause some issues as someone may have edited the same file you were working on, and you have to go through and make sure nothing gets screwed up.

## Check Out the App
<p>
<a href="https://manoa-forums-r1hv.vercel.app/">Deployed app on Vercel<a><br>
<a href="https://github.com/manoa-ics-forum">Source code<a><br>
<a href="https://manoa-ics-forum.github.io/">Group project page<a><br>
<p>