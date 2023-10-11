Vcl.ComCtrlsEx

***
Example 1:
<pre><code>
uses
  ...
  Vcl.ComCtrlsEx; // ListViewEdit
type
  TForm1 = class(TForm)
    ListView1: TListView;
    procedure FormCreate(Sender: TObject);
  private
    ListViewEdit: TListViewEdit; // ListViewEdit
  end;
implementation
...
procedure TForm1.FormCreate(Sender: TObject);
begin
  ListViewEdit := TListViewEdit.Create(ListView1); // When the ListView1 destroys, it automatically destroys.
end;
</code></pre>

***
Example 2:
<pre><code>
uses
  ...
  Vcl.ComCtrlsEx; // ListViewEdit
type
  TForm1 = class(TForm)
    ListView1: TListView;
    procedure FormCreate(Sender: TObject);
    procedure FormDestroy(Sender: TObject);
  private
    ListViewEdit: TListViewEdit; // ListViewEdit
  end;
implementation
...
procedure TForm1.FormCreate(Sender: TObject);
begin
  ListViewEdit := TListViewEdit.Create(nil); // Here gives nil, need to be manually destroy later.
  ListViewEdit.ListView := ListView1; // Set TListView component to implant.
end;
procedure TForm1.FormDestroy(Sender: TObject);
begin
  ListViewEdit.Free; // Destroy.
end;
</code></pre>

***
Limits the areas that are allowed for editing:
<pre><code>
uses
  ...
  Vcl.ComCtrlsEx; // ListViewEdit
type
  TForm1 = class(TForm)
    ListView1: TListView;
    procedure FormCreate(Sender: TObject);
  private
    ListViewEdit: TListViewEdit; // ListViewEdit
    procedure OnEditing(Sender: TObject; const FieldId: TFieldIndex; var AllowEdit: Boolean);
  end;
implementation
...
procedure TForm1.FormCreate(Sender: TObject);
begin
  ListViewEdit := TListViewEdit.Create(ListView1);
  ListViewEdit.OnActive := OnEditing;
end;
procedure TForm1.OnEditing(Sender: TObject; const FieldId: TFieldIndex; var AllowEdit: Boolean);
begin
  // Debar editing item.caption.
  if FieldId.Column = 0 then // Column 0 is item.caption.
    AllowEdit := False; // Declined to edit.
end;
</code></pre>