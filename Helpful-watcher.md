You can run this to automatically update when you change a koan:

`pip install pyinotify && python -m pyinotify -e IN_MODIFY -c 'python contemplate_koans.py' ./koans`