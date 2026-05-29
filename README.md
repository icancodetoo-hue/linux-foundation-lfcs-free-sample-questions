# Linux Foundation Certified System Administrator (LFCS) Free Sample Questions

Prepare for the **Linux Foundation Certified System Administrator** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/linux-foundation/lfcs/).*

## Sample Questions

### Question 1

Which of the following commands displays the contents of a gzip compressed tar archive?

- A) gzip archive.tgz | tar xvf -
- B) tar ztf archive.tgz
- C) gzip -d archive.tgz | tar tvf -
- D) tar cf archive.tgz

<details>
<summary>Click to reveal answer</summary>

**Answer: B) tar ztf archive.tgz**
</details>

---

### Question 2

Which of the following commands changes the ownership of file.txt to the user dan and the group staff?

- A) chown dan/staff file.txt
- B) chown dan:staff file.txt
- C) chown -u dan -g staff file.txt
- D) chown dan -g staff file.txt

<details>
<summary>Click to reveal answer</summary>

**Answer: B) chown dan:staff file.txt**
</details>

---

### Question 3

Which of the following commands can be used to determine how long the system has been running? (Choose TWO correct answers.)

- A) uptime
- B) up
- C) top
- D) uname -u
- E) time –up

<details>
<summary>Click to reveal answer</summary>

**Answer: A) uptime and C) top**
</details>

---

### Question 4

What is the output of the following command sequence?
for token in a b c; do
echo -n "$token ";
done

- A) anbncn
- B) a b c
- C) "a " "b " "c "
- D) token token token
- E) abc

<details>
<summary>Click to reveal answer</summary>

**Answer: B) a b c**
</details>

---

### Question 5

Which of the following commands will print the last 10 lines of a text file to the standard output?

- A) cat -n 10 filename
- B) dump -n 10 filename
- C) head -n 10 filename
- D) tail -n 10 filename

<details>
<summary>Click to reveal answer</summary>

**Answer: D) tail -n 10 filename**
</details>

---

### Question 6

Which of the following commands updates the linker cache of shared libraries?

- A) mkcache
- B) soconfig
- C) mkldconfig
- D) lddconfig
- E) ldconfig

<details>
<summary>Click to reveal answer</summary>

**Answer: E) ldconfig**
</details>

---

### Question 7

Which of the following commands reboots the system when using SysV init? (Choose TWO correct answers.)

- A) shutdown -r now
- B) shutdown -r "rebooting"
- C) telinit 6
- D) telinit 0
- E) shutdown -k now "rebooting"

<details>
<summary>Click to reveal answer</summary>

**Answer: A) shutdown -r now and C) telinit 6**
</details>

---

### Question 8

Which of the following commands moves and resumes in the background the last stopped shell job?

- A) run
- B) bg
- C) fg
- D) back

<details>
<summary>Click to reveal answer</summary>

**Answer: B) bg**
</details>

---

### Question 9

Which SysV init configuration file should be modified to disable the ctrl-alt-delete key combination?

- A) /etc/keys
- B) /proc/keys
- C) /etc/inittab
- D) /proc/inittab
- E) /etc/reboot

<details>
<summary>Click to reveal answer</summary>

**Answer: C) /etc/inittab**
</details>

---

### Question 10

Regarding the command:
nice -5 /usr/bin/prog
Which of the following statements is correct?

- A) /usr/bin/prog is executed with a nice level of -5
- B) /usr/bin/prog is executed with a nice level of 5
- C) /usr/bin/prog is executed with a priority of -5
- D) /usr/bin/prog is executed with a priority of 5

<details>
<summary>Click to reveal answer</summary>

**Answer: B) /usr/bin/prog is executed with a nice level of 5**
</details>

---

### Question 11

Which of the following commands will write a message to the terminals of all logged in users?

- A) bcast
- B) mesg
- C) print
- D) wall
- E) yell

<details>
<summary>Click to reveal answer</summary>

**Answer: D) wall**
</details>

---

### Question 12

Immediately after deleting 3 lines of text in vi and moving the cursor to a different line, which single character command will insert the deleted content below the current line?

- A) i (lowercase)
- B) (uppercase)
- C) p (lowercase)
- D) (uppercase)
- E) u (lowercase)

<details>
<summary>Click to reveal answer</summary>

**Answer: C) p (lowercase)**
</details>

---

### Question 13

Which of the following IPv4 networks are reserved by IANA for private address assignment and private routing? (Choose THREE correct answers.)

- A) 127.0.0.0/8
- B) 10.0.0.0/8
- C) 169.255.0.0/16
- D) 172.16.0.0/12
- E) 192.168.0.0/16

<details>
<summary>Click to reveal answer</summary>

**Answer: B) 10.0.0.0/8 and D) 172.16.0.0/12 and E) 192.168.0.0/16**
</details>

---

### Question 14

Instead of supplying an explicit device in /etc/fstab for mounting, what other options may be used to identify the intended partition? (Choose TWO correct answers.)

- A) FIND
- B) ID
- C) LABEL
- D) NAME
- E) UUID

<details>
<summary>Click to reveal answer</summary>

**Answer: C) LABEL and E) UUID**
</details>

---

### Question 15

Which of the following commands will change the quota for a specific user?

- A) edquota
- B) repquota
- C) quota -e
- D) quota

<details>
<summary>Click to reveal answer</summary>

**Answer: A) edquota**
</details>

---

### Question 16

Which of the following is the device file name for the second partition on the only SCSI drive?

- A) /dev/hda1
- B) /dev/sda2
- C) /dev/sd0a2
- D) /dev/sd1p2

<details>
<summary>Click to reveal answer</summary>

**Answer: B) /dev/sda2**
</details>

---

### Question 17

Which character, added to the end of a command, runs that command in the background as a child process of the current shell?

- A) !
- B) +
- C) &
- D) %
- E) #

<details>
<summary>Click to reveal answer</summary>

**Answer: C) &**
</details>

---

### Question 18

Which of the following environment variables overrides or extends the list of directories holding shared libraries?

- A) LD_LOAD_PATH
- B) LD_LIB_PATH
- C) LD_LIBRARY_PATH
- D) LD_SHARE_PATH
- E) LD_RUN_PATH

<details>
<summary>Click to reveal answer</summary>

**Answer: C) LD_LIBRARY_PATH**
</details>

---

### Question 19

Which of the following kernel parameters instructs the kernel to suppress most boot messages?

- A) silent
- B) verbose=0
- C) nomesg
- D) quiet

<details>
<summary>Click to reveal answer</summary>

**Answer: D) quiet**
</details>

---

### Question 20

Which of the following statements is correct when talking about /proc/?

- A) All changes to files in /proc/ are stored in /etc/proc.d/ and restored on reboot
- B) All files within /proc/ are read-only and their contents cannot be changed
- C) All changes to files in /proc/ are immediately recognized by the kernel
- D) All files within /proc/ are only readable by the root user

<details>
<summary>Click to reveal answer</summary>

**Answer: C) All changes to files in /proc/ are immediately recognized by the kernel**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch LFCS Practice Simulator**](https://mockingowl.com/exams/linux-foundation/lfcs/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full LFCS Exam**](https://mockingowl.com/exams/linux-foundation/lfcs/)

---

*LFCS practice test, Linux Foundation LFCS, LFCS exam, Linux system administrator certification, LFCS study guide, Linux certification cost*
