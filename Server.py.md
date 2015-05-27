import socket <br />
import sys <br />
from thread import * <br />

HOST = '' <br />
PORT = 8888 <br />
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM) <br />
print '[ok] socket create' <br />

try: <br />
&nbsp;&nbsp;&nbsp;&nbsp;s.bind((HOST, PORT)) <br />
except socket.error, msg: <br />
&nbsp;&nbsp;&nbsp;&nbsp;sys.exit()<br />
print '[ok] socket bind'<br />
s.listen(10)<br />
def client_thread(conn):<br />
&nbsp;&nbsp;&nbsp;&nbsp;while 1:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;data = conn.recv(1024)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if not data:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;print 'recv:', data<br />
&nbsp;&nbsp;&nbsp;&nbsp;conn.close()<br />
while 1:<br />
&nbsp;&nbsp;&nbsp;&nbsp;conn, addr = s.accept()<br />
&nbsp;&nbsp;&nbsp;&nbsp;start_new_thread(client_thread, (conn,))<br />
s.close()<br />


