---
title: '手撕flashAttention'
date: '2026-12-22T21:52:00+08:00'
draft: false
tags: ['总结']
categories: ['反思']
description: ''
---

flashattention,其實就是用滑動窗口滾動求解並維護一些數值，傳統softmax需要Q@K.transpose(-2,-1)全部的數值才可以
