# ==creating new user==

[[Ai-Env Commands]]getent passwd | cut -d: -f1,4
getent group
getent passwd | cut -d: -f1,4 | while IFS=: read user gid; do echo "User: $user, Group ID: $gid"
done


getent passwd | cut -d: -f1,4 | while IFS=: read user gid; do
    group=$(getent group $gid | cut -d: -f1)
    echo "User: $user, Primary Group: $group"
done


cat /etc/passwd
getentss passwd

useradd

userdel
groupadd
groupmod
groupdel
ps
usermod -aG
id
groups
