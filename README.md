import dns.resolver

def save_output(output, text):
    with open(output, "a") as f:  
        f.write(text + "\n")


target_domain = input("enter a domain:")
record_types = ["a","AAAA","NS","CNAME","MX","TXT"]

resolver = dns.resolver.Resolver()

for record_type in record_types:
    try:
        answer = resolver.resolve(target_domain, record_type)
    except dns.resolver.NoAnswer:
        continue
    print(f"{record_type} target record for {target_domain}:")
    for rdata in answer:
        line = f"{record_type}:{rdata}\n"
        print(line)
        save_output("/home/shesh/Desktop/project_no1/output",line)
