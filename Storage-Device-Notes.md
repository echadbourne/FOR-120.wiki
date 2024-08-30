# Storage Media

In general, mass storage technologies are grouped into three broad categories:
 - Magnetic Media (Hard Disks and Tapes)
 - Non-volatile memory (flash)
 - Optical media

Various HDD Forms

![image](https://github.com/user-attachments/assets/9fd22d13-2b4a-4527-8732-3fee2d8e9f9d)

Length of the drive
- 3.5"
- 2.5"
- 1.8"

Different types of drives (will mostly be seeing SATA)

![image](https://github.com/user-attachments/assets/7821f3c0-078f-4bf3-8670-27b6a4bf93b2)

"SCSI" - Small Computer System Interface
 - AKA Scuzzy
 - Lots of different form factors
 - Pin based

![image](https://github.com/user-attachments/assets/7761ee06-4cc3-4522-87e6-7c2a15d89370)

Some of them use "molex" power

![image](https://github.com/user-attachments/assets/98c37e54-d4a8-4e26-85fb-c27f9cfd614c)

## PATA and IDE Interface

 - 40 position connector; 39 pin interface
 - IDE Drive jumper options - Master, Slave, Cable select (Note original jumper setting prior to image)
 - Standard power connector
 - "IDE" - Integrated Drive Electronics (aka PATA)

![image](https://github.com/user-attachments/assets/b2dc7f2a-b61e-4937-9754-19250c0e2561)

![image](https://github.com/user-attachments/assets/a8e67536-418c-41cf-abb6-5aaa5484bd4c)

SATA - Serial Advanced Technology Attachment

![image](https://github.com/user-attachments/assets/32e1acd6-c295-4202-a0c5-413ad667a9ab)

SAS - Serial Attached SCSI

![image](https://github.com/user-attachments/assets/8ad86203-1ea5-4653-99c8-272d70d7dfb6)

They look the same!

### Speeds

![image](https://github.com/user-attachments/assets/8e17a073-5e3e-4fdd-9d88-1fc691722fe5)

## Disk Drive Basics

![image](https://github.com/user-attachments/assets/2581bd15-39d2-4507-af9a-39a9b3c58755)

### Where does data reside?

Disk Platter - round flat magnetic or ceramic discs in a hard drive that holds the actual data

Made of two materials
 - Substrate material
 - Magnetic media coating

Disk platter organization
 - Each platter has two sides
 - A hard drive can have multiple platters

![image](https://github.com/user-attachments/assets/15b9c594-a1a2-4984-8db7-a4fdfedbbf1b)

### Track

Concentric circles where all the information is stored
 - Modern disks contain 10k+ tracks
 - Each platter within a hard drive will have the same amount of tracks

![image](https://github.com/user-attachments/assets/0fbb3c1c-d010-488f-9091-94ab987fa91d)

### Cylinder

A group of tracks in a hard drive that can be accesses at the time time by the read/write head
 - Typically we refer to cylinder and not the track number

![image](https://github.com/user-attachments/assets/fb0a0d0a-9ae6-4385-ae1c-0b08cf41a168)

## Disk Drive Terminology

Number of cylinders (tracks), heads (sides) and sectors (aka CHS) uniquely identify the physical geometry of the storage units on a disk

CHS also yields disk capacity:
 - Capacity = Cylinders x Heads x Sectotrs x sector_size

Logical Block Addresses (LBA)

### Calculating Disk Capacity

![image](https://github.com/user-attachments/assets/410968e8-e478-4ebe-889b-22126f5a667d)

 - Odd heads because one is only accessible from one side (top or the bottom)

### Where does the data reside?

Why more than one platter?
 - More storage!

As more platters are added to the fixed HDD space, the gaps between each disk decreases 
 - More susceptible to vibrations and platter surface imperfections

The trend has been to decrease the number of platters by increasing the area density on each

# Sectors

A physical unit of hard drive data storage
 - A "bucket" to store parts of a file into
 - Typically 512 bytes in size + some additional bytes for internal drive control
 - 1 sector = 4096 (4K) bytes for new disks

+ info
 - ID Information - Sector # and status (good/bad)
 - Synchronization fields - helps drive controller guide the read process
 - ECC - Error correcting code that ensures data integrity

![image](https://github.com/user-attachments/assets/588074d1-4949-4087-a19f-0af527f79d18)

![image](https://github.com/user-attachments/assets/5ffce24b-f51d-4199-bf91-4dd07c45c148)

## Bad Sectors

Areas of the platter that are damaged and not useable

Caused by
 - Excessive read/writes
 - certain viruses
 - sudden voltage surges

The process of identifying bad sectors is defect mapping

Modern hard drives will have a pool of reserved sectors to pull from when one fails
 - Called Spare Sectoring

When Bad Sectors are identified, they can not easily be seen by any operating system
 - Typically hardware devices such as the PC-3000 is required

![image](https://github.com/user-attachments/assets/244bb18e-27b2-4f09-9b43-0f1989d985c7)

## File Fragmentation

![image](https://github.com/user-attachments/assets/f7b77276-8a07-4539-b8c0-32d142b7506a)

Increases seek time

# SSDs - Solid State Drives

![image](https://github.com/user-attachments/assets/e0eec7f8-594b-40cb-9cdb-3805797ddc00)

## Advantages of SSD over HD

 - Constant seek time (even for random access)
 - File fragmentation not an issue!
 - No moving parts, shake all you want! - No mechanical failure problems, fast startup time, no motor noise
 - Lighter in weight
 - Low power

## Problem Areas
 - Overwriting process is complicated and expensive (read-erase-modify-write cycle)
 - Cells have limited life cycles - wear leveling must be used
 - Data recovery issues
 - Data carving issues
 - Power faults can cause data loss or worse, a bricked device

## SSD Internals
 - Flash based storage (NAND flash)
 - Controller

![image](https://github.com/user-attachments/assets/2bcc757a-a3c7-4a9f-8cd8-f673b7ab34d2)

![image](https://github.com/user-attachments/assets/b5a83381-892a-461a-a6fe-5593a2b96eb8)

### Data storage
 - Data is written in blocks and pages
 - Mapping to LBA (sectors) is maintained

![image](https://github.com/user-attachments/assets/9f9973c1-8a35-49ff-a9d1-3d703eca9b3e)

 - This graphic is slightly wrong - something to do with the sizing
 - Smallest unit is section, in the page

## Erasing and Writing Amplification

Write is fast
 - But rewrite/overwrite involves additional erasing step
 - Entire blocks (not pages or sections) must be erased

![image](https://github.com/user-attachments/assets/638cbcf1-d1d0-4b46-a234-d7ba8cb2819e)

![image](https://github.com/user-attachments/assets/ba18ad6b-a103-4947-baa6-92e9eb865aa4)

![image](https://github.com/user-attachments/assets/221da330-d277-44ad-a6e0-5af78dc66a15)

## The TRIM command

Full deletion on a normal HDD
 - File is marked as deleted in the file system's database
 - HDD has no clue which sectors are freed up

SSDs need to know this info... Modern OS have support for this command
 - Windows 7+
 - Mac OSX 10.6.8+
 - Android 4.3+
 - Linux kernel 2.6.28+

## Over-provisioning

Individual memory cells have limited read/write cycles
 - Few thousand cycles (5000-50000)

Like hard disks
 - SSDs have extra capacity not accessible by normal users

Unlike hard disks
 - Approx. 10-25% more storage than states capacity
 - Overprovisioned areas are continuously used

## Forensics

Imaging (forensic data copy) issues?
 - Timing - will have to be faster with an SSD
 - Physical damage - need to be super careful physically with hard drive, power issues are a problem for SSDs

Access to deleted files?

Built in encryption?
 - Hardware encryption - built in
 - Most SSDs are self encrypting, HDDs are self encrypting
 - Most phones and laptops will have it set up by the manufacturer

Unpartitioned - Free space, cannot be accessed

Unallocated partition - space in a partition that is not being used

Slack space - at the block level. Unit is occupied but it doesnt fill the whole space 

![image](https://github.com/user-attachments/assets/c1a6cfc4-d7b5-4608-98dc-fb71c176e59e)
