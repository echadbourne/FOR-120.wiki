## Storage Media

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

