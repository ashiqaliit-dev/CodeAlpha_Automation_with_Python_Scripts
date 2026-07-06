# CodeAlpha_Automation_with_Python_Scripts
Goal: Automate a small, real-life repetitive task.  Pick One of These Ideas: Move all .jpg files from a folder to a new folder.  Extract all email addresses from a .txt file and save them to another file. Scrape the title of a fixed webpage and save it. Key Concepts Used: os, shutil, re, requests, file handling.
# ---------------------------------------------------
# Project Name:
# Email Address Extractor
#
# Objective:
# Read a text file, extract email addresses,
# remove duplicates and save them into another file.
#
# Programmer:
# Your Name
# ---------------------------------------------------

# Import Regular Expression module
import re

# Input and Output file names
input_file = "input.txt"
output_file = "emails.txt"

try:

    # Open input file in read mode
    with open(input_file, "r") as file:

        # Read complete file
        data = file.read()

    # Regular Expression Pattern
    pattern = r"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}"

    # Extract emails
    emails = re.findall(pattern, data)

    # Remove duplicate emails
    unique_emails = sorted(set(emails))

    # Save emails into output file
    with open(output_file, "w") as file:

        for email in unique_emails:
            file.write(email + "\n")

    # Display Results
    print("===================================")
    print(" Email Extraction Completed ")
    print("===================================")

    print("\nExtracted Email Addresses:\n")

    for email in unique_emails:
        print(email)

    print("\n-----------------------------------")
    print("Total Emails Found :", len(unique_emails))
    print("Output File :", output_file)
    print("-----------------------------------")

except FileNotFoundError:
    print("Input file not found.")

except Exception as error:
    print("An error occurred:")
    print(error)
