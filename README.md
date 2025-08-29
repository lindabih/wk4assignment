# wk4assignment
wk4assignment

# wk4assign.py
def modify_content(content):
    # Example modification: convert text to uppercase
    return content.upper()

filename = input("Enter the filename to read: ")

try:
    with open(filename, 'r') as infile:
        data = infile.read()
        modified_data = modify_content(data)
    output_filename = "modified_" + filename
    with open(output_filename, 'w') as outfile:
        outfile.write(modified_data)
    print(f"Modified content written to {output_filename}")
except FileNotFoundError:
    print(f"Error: The file '{filename}' was not found.")
except IOError:
    print(f"Error: Could not read the file '{filename}'.")

# Example files:
# Existing file: example.txt (contains "Hello World!")
# Not found file: missing.txt (does not exist)
