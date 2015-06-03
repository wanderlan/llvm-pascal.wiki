This is a graduation project to [http://www.iesb.br IESB], which is scheduled for delivery in July 2012. The supervisor of this project is Professor [http://lattes.cnpq.br/7746085908957322 Joel Guilherme da Silva Filho]. One of the authors of this project also created [http://extpascal.googlecode.com ExtPascal], which allows the development of Web 2.0 applications with Object Pascal.

==Objectives==

  # Create an [http://en.wikipedia.org/wiki/Object_Pascal Object Pascal] compiler following the specifications of the [http://www.freepascal.org/docs-html/ref/ref.html Free Pascal language reference guide] and [http://docwiki.embarcadero.com/RADStudio/en/Delphi_Language_Guide_Index Delphi language guide], which corresponds to [http://www.freepascal.org Free Pascal 2.6] (Delphi mode) and [http://www.embarcadero.com/products/delphi Delphi XE3]. 
  # Use [http://llvm.org LLVM (Low Level Virtual Machine)] compiler backend (multiplatform code generator and optimizer). 
  # The compiler frontend (scanner and parser) will be [http://en.wikipedia.org/wiki/Self-hosting self-hosted], in other words, created in the Object Pascal language and compiling itself. 
  # Use and compile Free Pascal [http://lazarus-ccr.sourceforge.net/docs/rtl/index.html RTL (Runtime Library)] and its [http://lazarus-ccr.sourceforge.net/docs/fcl/index.html FCL (Free Component Library)]. 
  # Use the same [http://www.freepascal.org/docs.html Free Pascal documentation] with minimal exceptions. 
  # Use [http://code.google.com/p/quest-tester/ Quest] concepts and the Free Pascal [http://www.freepascal.org/testsuite/cgi-bin/testsuite.cgi test suite] to control its quality. 
  # Compile the [http://lazarus.freepascal.org Lazarus] IDE for Windows or Linux as a rule passage to reach version 1.0. 
  # Use the [http://en.wikipedia.org/wiki/KISS_principle KISS principle] (minimalism) to keep the source code as simple, compact and efficient as possible. 
  # Allow average developers understand, document, correct, optimize and develop the compiler frontend. 
  # The techniques used will follow, at first, the [http://www.amazon.com/Compilers-Principles-Techniques-Tools-2nd/dp/0321486811 Dragon Book] 2nd edition. 

==Motivation==

The aim of this work is to produce a compiler that can be used to develop real applications, but at the same time can have its source used for teaching purposes, serving as a case for modern building techniques. The chosen language is Object Pascal, for which there is a large base of applications, libraries, utilities and components, many with open source [http://www.torry.net [1]]. There are other advantages in choosing Object Pascal for this work described in these links: [http://wiki.freepascal.org/Why_use_Pascal [2]] and [http://www.at.freepascal.org/advantage.html [3]]. In 2005 there were over 1.7 million Object Pascal programmers. The Object Pascal dialect which became the de facto standard market was the Object Pascal used by Delphi. Only two compilers currently can build such applications, a commercial (Delphi, which closed source until version XE2 (2011) was developed in C and x86 assembly [https://forums.embarcadero.com/thread.jspa?messageID=252757 [4]]) and another open source (Free Pascal, developed in Pascal). Considering the Free Pascal, why create another open source Object Pascal compiler? The first reason is that there isn't a compiler for LLVM using Object Pascal. But the big driver is the size and complexity of the Free Pascal compiler, which for over 15 years of development and contributions of 55 active developers, today has more than 210,000 lines of code (see http://www.ohloh.net/p/freepascal), which makes it unfeasible to study and very difficult to understand even for experienced programmers. The purpose of LLVM-Pascal is to have a similar functionality with up to 4000 lines of code (52 times smaller). The idea is that the LLVM-Free Pascal is for Pascal/Delphi, what [http://www.minix3.org Minix] is for Linux/Unix, and also to be able to be used on the same projects where the Free Pascal and Delphi can.  

==Limitations==

Assembly Code (ASM command) directly programmed in Object Pascal source code is not supported. This requires the redevelopment of such functions in Object Pascal or its assembly using external tools with traditional link-editing. 

==Syntactic differences==

LLVM-Pascal tries to follow the same grammar of Delphi Object Pascal. But there are some subtle differences: The LLVM-Pascal finds many syntax errors in source that ship with Delphi, because it has a stricter parser, for example commas and semicolons missing or left. Fixing the sources they will compile correctly on both compilers and also in the FPC. The following syntax, initialization of procedural types with calling convention, is accepted in Delphi:

{{{
  var
    IdSslCtxSetVerifyDepth : procedure(ctx: PSSL_CTX; depth: Integer); cdecl = nil;
}}}

In LLVM-Pascal for consistency reasons must be replaced by: 

{{{
  var
    IdSslCtxSetVerifyDepth : procedure(ctx: PSSL_CTX; depth: Integer) cdecl = nil;
}}}

Without the penultimate semicolon. This syntax, more consistent, it is also accepted by the FPC and Delphi.
