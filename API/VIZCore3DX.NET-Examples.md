# VIZCore3DX.NET GitHub Examples Reference

> Source: https://github.com/softhills3d/VIZCore3DX.NET
> Collected: 2026-02-17
> 14 example projects

---

## Table of Contents

| # | Project | Category |
|---|---------|----------|
| 1 | Demo | General demo (model, objects, section, view, UDA, notes) |
| 2 | Search | QuickSearch with keyword-based node filtering |
| 3 | SearchSpace | Spatial bounding box search with FromZone |
| 4 | SelectByBox_IncludeAssembly | Box selection with parent assembly inclusion |
| 5 | Clash | Interference/clash testing between groups |
| 6 | ClashTest_MoveTest | Moving group interference with path-based checks |
| 7 | SectionBoxControl | Section box creation, resize, offset movement |
| 8 | SectionBoxSize | Section box sizing with trackbars and frame labels |
| 9 | CameraDataSaver | Camera data save/load with timed transitions |
| 10 | Snapshot | Snapshot creation, restore, JSON export/import |
| 11 | Recording | Screen recording via ffmpeg |
| 12 | Frame | Frame/grid line management with axes |
| 13 | VIZXtoVIZ | VIZX to VIZ format conversion |
| 14 | CustomModelTree | Custom TreeView with lazy-loading and visibility sync |

---

## 1. VIZCore3DX.NET.Demo

**Path:** `WinForms/VIZCore3DX.NET.Demo/FrmMain.cs`

```csharp
﻿using System;
using System.Collections.Generic;
using System.Drawing;
using System.Windows.Forms;
using VIZCore3DX.NET.Data;

namespace VIZCore3DX.NET.Demo
{
    public partial class FrmMain : Form
    {
        // VIZCore3DX.NET 선언
        public VIZCore3DX.NET.VIZCore3DXControl vizcore3dx { get; set; }

        public FrmMain()
        {
            InitializeComponent();

            VIZCore3DX.NET.ModuleInitializer.Run();

            vizcore3dx = new VIZCore3DX.NET.VIZCore3DXControl();
            vizcore3dx.Dock = DockStyle.Fill;
            splitContainer2.Panel1.Controls.Add(vizcore3dx);

            vizcore3dx.OnInitializedVIZCore3DX += VIZCore3DX_OnInitializedVIZCore3DX;
        }

        private void VIZCore3DX_OnInitializedVIZCore3DX(object sender, EventArgs e)
        {
            // ================================================================
            // Example
            // ================================================================
            // 라이선스 파일을 통한 인증
            //vizcore3dx.License.LicenseFile("C:\\Temp\\VIZCore3DX.NET.lic");

            // 라이선스 서버를 통한 인증
            //vizcore3dx.License.LicenseServer("127.0.0.1", 8901);


            // ================================================================
            // License
            // ================================================================
            VIZCore3DX.NET.Data.LicenseResults result = vizcore3dx.License.LicenseFile("C:\\License\\VIZCore3DX.NET.lic");
            if (result != VIZCore3DX.NET.Data.LicenseResults.SUCCESS)
            {
                MessageBox.Show(string.Format("LICENSE CODE : {0}", result.ToString()), "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            InitializeVIZCore3DX();
            InitializeVIZCore3DXEvent();
        }

        private void InitializeVIZCore3DXEvent()
        {
            // Section Event
            vizcore3dx.Section.OnSectionEvent += Section_OnSectionEvent;
        }

        private void InitializeVIZCore3DX()
        {
            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 차단
            // ================================================================
            vizcore3dx.BeginUpdate();

            // ================================================================
            // 설정 - 툴바
            // ================================================================
            vizcore3dx.ToolbarMain.Visible = true;
            //vizcore3dx.ToolbarNote.Visible = false;
            //vizcore3dx.ToolbarMeasure.Visible = false;
            //vizcore3dx.ToolbarSection.Visible = false;
            //vizcore3dx.ToolbarSnapshot.Visible = false;

            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 재시작
            // ================================================================
            vizcore3dx.EndUpdate();
        }


        //==========================================================================
        // Model
        //==========================================================================
        private void btnOpenModel_Click(object sender, EventArgs e)
        {
            OpenFileDialog dlg = new OpenFileDialog();
            dlg.Filter = vizcore3dx.Model.OpenFilter;
            if (dlg.ShowDialog() != DialogResult.OK) return;

            vizcore3dx.Model.Open(dlg.FileName);
        }

        private void btnAddModels_Click(object sender, EventArgs e)
        {
            OpenFileDialog dlg = new OpenFileDialog();
            dlg.Filter = vizcore3dx.Model.OpenFilter;
            dlg.Multiselect = true;
            if (dlg.ShowDialog() != DialogResult.OK) return;

            vizcore3dx.Model.Add(dlg.FileNames);
        }

        private void btnCloseModel_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.Model.Close();
        }

        private void btnModelBoundBox_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            VIZCore3DX.NET.Data.BoundBox3D box =
                vizcore3dx.Model.BoundBox;

            MessageBox.Show(box.ToString(), "Model BoundBox", MessageBoxButtons.OK, MessageBoxIcon.Information);
        }


        //==========================================================================
        // Object
        //==========================================================================
        private void btnAllObjects_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            List<VIZCore3DX.NET.Data.Node> nodes =
                vizcore3dx.Object3D.FromFilter(VIZCore3DX.NET.Data.Object3dFilter.ALL);

            if (nodes.Count == 0)
            {
                MessageBox.Show("Node count is 0", "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            dgView.DataSource = nodes;
        }

        private void btnSelectedAllObjects_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            List<VIZCore3DX.NET.Data.Node> nodes =
                vizcore3dx.Object3D.FromFilter(VIZCore3DX.NET.Data.Object3dFilter.SELECTED_ALL);

            if (nodes.Count == 0)
            {
                MessageBox.Show("Node count is 0", "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            dgView.DataSource = nodes;
        }

        private void btnSelectedTopObjects_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            List<VIZCore3DX.NET.Data.Node> nodes =
                vizcore3dx.Object3D.FromFilter(VIZCore3DX.NET.Data.Object3dFilter.SELECTED_TOP);

            if (nodes.Count == 0)
            {
                MessageBox.Show("Node count is 0", "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            dgView.DataSource = nodes;
        }


        //==========================================================================
        // Section
        //==========================================================================
        #region Section
        private void btnAddSectionBox_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            VIZCore3DX.NET.Data.SectionItem section = vizcore3dx.Section.AddBox(false);

            MessageBox.Show(section.BoundBox.ToString(), "BoundBox", MessageBoxButtons.OK, MessageBoxIcon.Information);
        }

        private void btnClearSection_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.Section.Clear();
        }

        private void btnUpdateSectionBoxSize_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            VIZCore3DX.NET.Data.BoundBox3D box = vizcore3dx.Model.BoundBox;

            float minX = box.MinX + (box.LengthX / 4);
            float minY = box.MinY + (box.LengthY / 4);
            float minZ = box.MinZ + (box.LengthZ / 4);

            float maxX = box.MaxX - (box.LengthX / 4);
            float maxY = box.MaxY - (box.LengthY / 4);
            float maxZ = box.MaxZ - (box.LengthZ / 4);

            box.MinX = minX;
            box.MinY = minY;
            box.MinZ = minZ;

            box.MaxX = maxX;
            box.MaxY = maxY;
            box.MaxZ = maxZ;

            vizcore3dx.Section.Clear();
            VIZCore3DX.NET.Data.SectionItem section = vizcore3dx.Section.AddBox(true);

            vizcore3dx.Section.SetBoxSize(section.ID, box);
        }

        /// <summary>
        /// 단면상자 핸들 활성화
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnShowHandle_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.Section.ShowHandle();
        }

        /// <summary>
        /// Get Center
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnGetCenter_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            Vertex3D center = vizcore3dx.Section.GetCenter((uint)Convert.ToInt32(cbSectionID.SelectedItem), Convert.ToInt32(cbSectionSubID.SelectedItem));

            txtSectionX.Text = center.X.ToString();
            txtSectionY.Text = center.Y.ToString();
            txtSectionZ.Text = center.Z.ToString();
        }

        /// <summary>
        /// Set Center
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnSetCenter_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            if (String.IsNullOrEmpty(txtCenterPosition.Text)) return;

            float position = Convert.ToSingle(txtCenterPosition.Text);
            vizcore3dx.Section.SetCenter((uint)Convert.ToInt32(cbSectionID.SelectedItem), Convert.ToInt32(cbSectionSubID.SelectedItem), position);
        }

        private void Section_OnSectionEvent(object sender, Event.EventManager.SectionEventArgs e)
        {
            cbSectionID.SelectedIndexChanged -= cbSectionID_SelectedIndexChanged;

            // Section 생성 이벤트
            if (e.EventType == Manager.SectionManager.EventType.Created)
            {
                cbSectionSubID.Items.Clear();

                cbSectionID.Items.Add(e.Section.ID);
                cbSectionID.SelectedItem = e.Section.ID;

                if (e.Section.SectionType == Manager.SectionManager.SectionTypes.SECTION)
                {
                    cbSectionSubID.Items.Add(-1);
                    cbSectionSubID.SelectedItem = -1;
                }
                else
                {
                    for (int i = 0; i < e.Section.Planes.Count; i++)
                    {
                        cbSectionSubID.Items.Add(i);
                    }
                    cbSectionSubID.SelectedItem = 0;
                }
            }
            // Section 삭제 이벤트
            else if (e.EventType == Manager.SectionManager.EventType.Deleted)
            {
                cbSectionID.Items.Remove(e.Section.ID);
                cbSectionSubID.Items.Clear();
            }

            cbSectionID.SelectedIndexChanged += cbSectionID_SelectedIndexChanged;
        }

        private void cbSectionID_SelectedIndexChanged(object sender, EventArgs e)
        {
            SectionItem section = vizcore3dx.Section.FromID((uint)Convert.ToInt32(cbSectionID.SelectedItem));

            cbSectionSubID.Items.Clear();

            if (section.SectionType == Manager.SectionManager.SectionTypes.SECTION)
            {
                cbSectionSubID.Items.Add(-1);
                cbSectionSubID.SelectedItem = -1;
            }
            else
            {
                for (int i = 0; i < section.Planes.Count; i++)
                {
                    cbSectionSubID.Items.Add(i);
                }

                cbSectionSubID.SelectedItem = 0;
            }
        }
        #endregion

        //==========================================================================
        // View
        //==========================================================================
        #region View
        private void btnXrayEnable_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.View.XRay.Enable = true;
        }

        private void btnXrayDisable_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.View.XRay.Enable = false;
        }

        private void btnXrayColor1_Click(object sender, EventArgs e)
        {
            vizcore3dx.View.XRay.ColorType = VIZCore3DX.NET.Data.XRayColorTypes.SELECTION_COLOR;
        }

        private void btnXrayColor2_Click(object sender, EventArgs e)
        {
            vizcore3dx.View.XRay.ColorType = VIZCore3DX.NET.Data.XRayColorTypes.OBJECT_COLOR;
        }

        private void btnXraySelectObjects_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            string keyword = txtXrayObjects.Text;

            if (String.IsNullOrEmpty(keyword) == true)
            {
                MessageBox.Show("Keyword is empty", "Keyword", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            List<VIZCore3DX.NET.Data.Node> items =
                vizcore3dx.Object3D.Find.QuickSearch(keyword, false);

            if (items.Count == 0)
            {
                MessageBox.Show("Node count is 0", "Objects", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            vizcore3dx.View.XRay.Clear();
            vizcore3dx.View.XRay.Select(items, true);
        }

        private void btnXrayClearObjects_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.View.XRay.Clear();
        }

        private void btnSetColor_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            string keyword = txtColorObjects.Text;

            if (String.IsNullOrEmpty(keyword) == true)
            {
                MessageBox.Show("Keyword is empty", "Keyword", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            List<VIZCore3DX.NET.Data.Node> items =
                vizcore3dx.Object3D.Find.QuickSearch(keyword, false);

            if (items.Count == 0)
            {
                MessageBox.Show("Node count is 0", "Objects", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            vizcore3dx.Object3D.Color.SetColor(items, Color.Yellow);
        }

        private void btnRestoreColor_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.Object3D.Color.RestoreColor();
            //vizcore3dx.Object3D.Color.Restore();
            //vizcore3dx.Object3D.Color.RestoreAll();
            //vizcore3dx.Object3D.Color.RestoreColorAll();
        }

        private void btnSetAlpha_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            string keyword = txtAlphaObjects.Text;

            if (String.IsNullOrEmpty(keyword) == true)
            {
                MessageBox.Show("Keyword is empty", "Keyword", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            List<VIZCore3DX.NET.Data.Node> items =
                vizcore3dx.Object3D.Find.QuickSearch(keyword, false);

            if (items.Count == 0)
            {
                MessageBox.Show("Node count is 0", "Objects", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            vizcore3dx.Object3D.Color.SetAlpha(items, 50);
        }

        private void btnRestoreAlpha_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.Object3D.Color.RestoreAlpha();
            //vizcore3dx.Object3D.Color.RestoreAll();
            //vizcore3dx.Object3D.Color.RestoreColorAll();
        }

        /// <summary>
        /// 선택된 개체 재선택 시, 상위 개체 선택 기능 활성화/비활성화
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void ckEnableParentSelection_CheckedChanged(object sender, EventArgs e)
        {
            vizcore3dx.View.EnableParentSelection = ckEnableParentSelection.Checked;
        }

        /// <summary>
        /// Mouse Double Click 시, 선택된 모델 초점 및 자동화면 맞춤 활성화/비활성화.
        /// 노드를 더블클릭 할 경우 해당 노드로 카메라 이동
        /// 배경을 더블클릭 할 경우 전체 모델이 화면에 보이도록 카메라 이동
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void ckEnableDoubleClickFocusAndFit_CheckedChanged(object sender, EventArgs e)
        {
            vizcore3dx.View.EnableDoubleClickFocusAndFit = ckEnableDoubleClickFocusAndFit.Checked;
        }

        /// <summary>
        /// 개체 선택 활성화/비활성화
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void ckEnableSelection_CheckedChanged(object sender, EventArgs e)
        {
            vizcore3dx.View.EnableSelection = ckEnableSelection.Checked;
        }

        /// <summary>
        /// 마우스 오른쪽 버튼으로 개체 선택 활성화/비활성. 기본값 True
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void ckEnableSelectionMouseRButtonUp_CheckedChanged(object sender, EventArgs e)
        {
            vizcore3dx.View.EnableSelectionMouseRButtonUp = ckEnableSelectionMouseRButtonUp.Checked;
        }

        /// <summary>
        ///  확대/축소 비율
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void numZoomRatio_ValueChanged(object sender, EventArgs e)
        {
            vizcore3dx.View.ZoomRatio = Convert.ToSingle(numZoomRatio.Value);
        }

        /// <summary>
        /// 선택된 개체의 BoundBox 가져오기
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnViewGetBoundBox_Click(object sender, EventArgs e)
        {
            Node node = vizcore3dx.Object3D.FromFilter(Object3dFilter.SELECTED_TOP)[0];
            if (node == null) return;

            Data.BoundBox3D bb = node.GetBoundBox();

            txtViewBounboxMinX.Text = bb.MinX.ToString();
            txtViewBounboxMinY.Text = bb.MinY.ToString();
            txtViewBounboxMinZ.Text = bb.MinZ.ToString();

            txtViewBounboxMaxX.Text = bb.MaxX.ToString();
            txtViewBounboxMaxY.Text = bb.MaxY.ToString();
            txtViewBounboxMaxZ.Text = bb.MaxZ.ToString();
        }

        /// <summary>
        /// Box Zoom
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnViewBoxZoom_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            if (String.IsNullOrEmpty(txtViewBounboxMinX.Text)
                || String.IsNullOrEmpty(txtViewBounboxMinY.Text)
                || String.IsNullOrEmpty(txtViewBounboxMinZ.Text)
                || String.IsNullOrEmpty(txtViewBounboxMaxX.Text)
                || String.IsNullOrEmpty(txtViewBounboxMaxY.Text)
                || String.IsNullOrEmpty(txtViewBounboxMaxZ.Text)) return;

            float minX = Convert.ToSingle(txtViewBounboxMinX.Text);
            float minY = Convert.ToSingle(txtViewBounboxMinY.Text);
            float minZ = Convert.ToSingle(txtViewBounboxMinZ.Text);

            float maxX = Convert.ToSingle(txtViewBounboxMaxX.Text);
            float maxY = Convert.ToSingle(txtViewBounboxMaxY.Text);
            float maxZ = Convert.ToSingle(txtViewBounboxMaxZ.Text);

            Data.Vector3D min = new Vector3D(minX, minY, minZ);
            Data.Vector3D max = new Vector3D(maxX, maxY, maxZ);

            TimeSpan timeSpan = TimeSpan.FromSeconds(1);

            vizcore3dx.View.BoxZoom(min, max, timeSpan);
        }
        #endregion

        //==========================================================================
        // UDA
        //==========================================================================
        #region UDA
        private void btnUDAInfo_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            string keyword = txtUDA1.Text;

            if (String.IsNullOrEmpty(keyword) == true)
            {
                MessageBox.Show("Keyword is empty", "Keyword", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            List<VIZCore3DX.NET.Data.Node> items =
                vizcore3dx.Object3D.Find.QuickSearch(keyword, false);

            if (items.Count == 0)
            {
                MessageBox.Show("Node count is 0", "Objects", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            //vizcore3dx.Object3D.UDA.FromEntry(items[0].EntityID, items[0].Index) 함수 대체 소스 수정
            Dictionary<string, string> uda = vizcore3dx.Object3D.UDA.FromNode(items[0]).ToDictionary();

            List<string> keyItems = new List<string>();
            List<string> valueItems = new List<string>();

            ICollection<string> keys = uda.Keys;
            foreach (string key in keys)
            {
                keyItems.Add(key);
            }

            ICollection<string> values = uda.Values;
            foreach (string value in values)
            {
                valueItems.Add(value);
            }

            lvUDAResult.Columns[0].Text = "Key";
            lvUDAResult.Columns[1].Text = "Value";

            if (lvUDAResult.Items.Count > 0) lvUDAResult.Items.Clear();

            for (int i = 0; i < keyItems.Count; i++)
            {
                ListViewItem listView = new ListViewItem(new string[] { keyItems[i], valueItems[i] });
                lvUDAResult.Items.Add(listView);
            }
        }

        private void btnUDAKeys_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            List<string> keys = vizcore3dx.Object3D.UDA.Names;

            if (keys.Count == 0)
            {
                MessageBox.Show("UDA-Key is null", "Objects", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            lvUDAResult.Columns[0].Text = "Key";
            lvUDAResult.Columns[1].Text = "Value";

            if (lvUDAResult.Items.Count > 0) lvUDAResult.Items.Clear();

            for (int i = 0; i < keys.Count; i++)
            {
                ListViewItem listView = new ListViewItem(new string[] { keys[i] });
                lvUDAResult.Items.Add(listView);
            }
        }

        private void btnUDAValues_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            string keyword = txtUDAKey.Text;

            if (String.IsNullOrEmpty(keyword) == true)
            {
                MessageBox.Show("Keyword is empty", "Keyword", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            List<string> values = vizcore3dx.Object3D.UDA.GetValues(keyword);

            if (values.Count == 0)
            {
                MessageBox.Show("UDA-Value is null", "Objects", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            lvUDAResult.Columns[0].Text = "Key";
            lvUDAResult.Columns[1].Text = "Value";

            if (lvUDAResult.Items.Count > 0) lvUDAResult.Items.Clear();

            for (int i = 0; i < values.Count; i++)
            {
                ListViewItem listView = new ListViewItem(new string[] { keyword, values[i] });
                lvUDAResult.Items.Add(listView);
            }
        }

        private void btnUDANodes_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            string key = txtUDAKey1.Text;

            if (String.IsNullOrEmpty(key) == true)
            {
                MessageBox.Show("Keyword is empty", "Keyword", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            string val = txtUDAValue1.Text;

            if (String.IsNullOrEmpty(val) == true)
            {
                MessageBox.Show("Keyword is empty", "Keyword", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            List<VIZCore3DX.NET.Data.Node> nodes = vizcore3dx.Object3D.UDA.GetCategoryNameValueNodes("General", key, val, false);

            if (nodes.Count == 0)
            {
                MessageBox.Show("Node count is 0", "Objects", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            lvUDAResult.Columns[0].Text = "EntityID";
            lvUDAResult.Columns[1].Text = "Index";

            if (lvUDAResult.Items.Count > 0) lvUDAResult.Items.Clear();

            for (int i = 0; i < nodes.Count; i++)
            {
                ListViewItem listView = new ListViewItem(new string[] { nodes[i].EntityID.ToString(), nodes[i].Index.ToString() });
                lvUDAResult.Items.Add(listView);
            }
        }
        #endregion

        //==========================================================================
        // Note
        //==========================================================================
        #region Note
        /// <summary>
        /// 표면 노트 추가
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnNoteSurfaceNote_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;
            vizcore3dx.Note.AddNoteSurfaceDialog();
        }

        /// <summary>
        /// 2D 노트 추가
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnNote2DNote_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;
            vizcore3dx.Note.AddNote2DDialog();
        }

        /// <summary>
        /// 3D 노트 추가
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnNote3DNote_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;
            vizcore3dx.Note.AddNote3DDialog();
        }

        /// <summary>
        /// 선택된 노트 삭제
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnNoteDelete_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;
            vizcore3dx.Note.Delete();
        }

        /// <summary>
        /// 노트 모두 삭제
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnNoteClear_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;
            vizcore3dx.Note.Clear();
        }

        /// <summary>
        /// Box Fill Color 변경
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnNoteBoxFillColor_Click(object sender, EventArgs e)
        {
            ColorDialog dlg = new ColorDialog();
            dlg.AllowFullOpen = true;
            dlg.ShowHelp = true;
            dlg.Color = btnNoteBoxFillColor.BackColor;

            if (dlg.ShowDialog() != DialogResult.OK) return;

            btnNoteBoxFillColor.BackColor = dlg.Color;

            NoteStyle noteStyle = vizcore3dx.Note.GetStyle();
            noteStyle.BoxFillColor = Color.FromArgb(Convert.ToInt32(numNoteBoxFillAlpha.Value), dlg.Color.R, dlg.Color.G, dlg.Color.B);
            vizcore3dx.Note.SetStyle(noteStyle);
        }

        /// <summary>
        /// Box Stroke Color 변경
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnNoteBoxStrokeColor_Click(object sender, EventArgs e)
        {
            ColorDialog dlg = new ColorDialog();
            dlg.AllowFullOpen = true;
            dlg.ShowHelp = true;
            dlg.Color = btnNoteBoxStrokeColor.BackColor;

            if (dlg.ShowDialog() != DialogResult.OK) return;

            btnNoteBoxStrokeColor.BackColor = dlg.Color;

            NoteStyle noteStyle = vizcore3dx.Note.GetStyle();
            noteStyle.BoxStrokeColor = Color.FromArgb(Convert.ToInt32(numNoteBoxStrokeAlpha.Value), dlg.Color.R, dlg.Color.G, dlg.Color.B);
            vizcore3dx.Note.SetStyle(noteStyle);
        }

        /// <summary>
        /// 배경색 없음 옵션
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void ckNoteBackgroundTransparent_CheckedChanged(object sender, EventArgs e)
        {
            if (ckNoteBackgroundTransparent.Checked == true)
            {
                NoteStyle noteStyle = vizcore3dx.Note.GetStyle();
                noteStyle.BoxFillColor = Color.FromArgb(0, btnNoteBoxFillColor.BackColor.R, btnNoteBoxFillColor.BackColor.G, btnNoteBoxFillColor.BackColor.B);
                noteStyle.BoxStrokeColor = Color.FromArgb(0, btnNoteBoxStrokeColor.BackColor.R, btnNoteBoxStrokeColor.BackColor.G, btnNoteBoxStrokeColor.BackColor.B);
                vizcore3dx.Note.SetStyle(noteStyle);
            }
            else
            {
                NoteStyle noteStyle = vizcore3dx.Note.GetStyle();
                noteStyle.BoxFillColor = Color.FromArgb(Convert.ToInt32(numNoteBoxFillAlpha.Value), btnNoteBoxFillColor.BackColor.R, btnNoteBoxFillColor.BackColor.G, btnNoteBoxFillColor.BackColor.B);
                noteStyle.BoxStrokeColor = Color.FromArgb(Convert.ToInt32(numNoteBoxStrokeAlpha.Value), btnNoteBoxStrokeColor.BackColor.R, btnNoteBoxStrokeColor.BackColor.G, btnNoteBoxStrokeColor.BackColor.B);
                vizcore3dx.Note.SetStyle(noteStyle);
            }

        }
        #endregion

        //==========================================================================
        // ModelTree
        //==========================================================================
        #region ModelTree
        /// <summary>
        /// ModelTree Focus
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnModelTreeFocus_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;
            if (String.IsNullOrEmpty(txtModelTreeIndex.Text)) return;

            Node node = vizcore3dx.Object3D.GetNodes(txtModelTreeIndex.Text)[0];
            if (node == null) return;

            vizcore3dx.ModelTree.Focus(node);
        }
        #endregion
    }
}
```

---

## 2. VIZCore3DX.NET.Search

**Path:** `WinForms/VIZCore3DX.NET.Search/Form1.cs`

```csharp
﻿using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace VIZCore3DX.NET.Search
{
    public partial class Form1 : Form
    {
        /// <summary>
        /// VIZCore3DX.NET Control
        /// </summary>
        public VIZCore3DX.NET.VIZCore3DXControl vizcore3dx { get; set; }

        public Form1()
        {
            InitializeComponent();

            // VIZCore3DX Module Init
            VIZCore3DX.NET.ModuleInitializer.Run();
            vizcore3dx = new VIZCore3DXControl();
            vizcore3dx.Dock = DockStyle.Fill;
            vizcore3dx.OnInitializedVIZCore3DX += VIZCore3D_OnInitializedVIZCore3D;

            // Panel Control Add
            splitContainer1.Panel2.Controls.Add(vizcore3dx);
        }

        private void VIZCore3D_OnInitializedVIZCore3D(object sender, EventArgs e)
        {
            // 라이선스 서버를 통한 인증
            vizcore3dx.License.LicenseServer("192.168.0.215", 8901);

            vizcore3dx.Model.EnableBody = false;

            InitializeVIZCore3DXEvent();
        }

        /// <summary>
        /// VIZCore3DX.NET 전역 이벤트 초기화
        /// </summary>
        private void InitializeVIZCore3DXEvent()
        {
            
        }

        private void btnSearch1_Click(object sender, EventArgs e)
        {
            vizcore3dx.ShowWaitForm("Searching...", "Searching...");

            List<string> keyword = new List<string>();
            keyword.Add(txtKeyword1.Text.Trim());

            List<Data.Node> nodes = vizcore3dx.Object3D.Find.QuickSearch
            (keyword
              , false /* Join Condition : True - And, False - Or */
              , false /* True : Assembly Only, False : Assembly + Part */
              , true /* True : Visible Only, False : All Node */
              , false /* True : Selected Object, False : All Node */
              , false /* True : Full Match, False : Contains */
            );

            vizcore3dx.Object3D.Select(nodes, true);

            lvResult1.Items.Clear();

            lvResult1.BeginUpdate();
            foreach (VIZCore3DX.NET.Data.Node item in nodes)
            {
                ListViewItem lvi = new ListViewItem(new string[] { item.Index.ToString(), item.EntityID.ToString(), item.NodeName });
                lvResult1.Items.Add(lvi);
            }
            lvResult1.EndUpdate();

            vizcore3dx.CloseWaitForm();
        }

        private void btnSearch2_Click(object sender, EventArgs e)
        {
            vizcore3dx.ShowWaitForm("Searching...", "Searching...");

            List<string> keyword = new List<string>();
            keyword.Add("*OBST*");
            keyword.Add("*INSU*");

            List<Data.Node> nodes = vizcore3dx.Object3D.Find.QuickSearch
            (keyword
              , false /* Join Condition : True - And, False - Or */
              , false /* True : Assembly Only, False : Assembly + Part */
              , true /* True : Visible Only, False : All Node */
              , false /* True : Selected Object, False : All Node */
              , false /* True : Full Match, False : Contains */
            );

            vizcore3dx.Object3D.Select(nodes, true);

            lvResult2.Items.Clear();

            lvResult2.BeginUpdate();
            foreach (VIZCore3DX.NET.Data.Node item in nodes)
            {
                ListViewItem lvi = new ListViewItem(new string[] { item.Index.ToString(), item.EntityID.ToString(), item.NodeName });
                lvResult2.Items.Add(lvi);
            }
            lvResult2.EndUpdate();

            vizcore3dx.CloseWaitForm();
        }

        private void btnSearch3_Click(object sender, EventArgs e)
        {
            vizcore3dx.ShowWaitForm("Searching...", "Searching...");            

            List<Data.Node> nodes = vizcore3dx.Object3D.Find.QuickSearch(txtKeyword3.Text.Trim(), false);

            vizcore3dx.Object3D.Show(nodes, false);

            lvResult3.Items.Clear();

            lvResult3.BeginUpdate();
            foreach (VIZCore3DX.NET.Data.Node item in nodes)
            {
                ListViewItem lvi = new ListViewItem(new string[] { item.Index.ToString(), item.EntityID.ToString(), item.NodeName });
                lvResult3.Items.Add(lvi);
            }
            lvResult3.EndUpdate();

            vizcore3dx.CloseWaitForm();
        }
    }
}
```

---

## 3. VIZCore3DX.NET.SearchSpace

**Path:** `WinForms/VIZCore3DX.NET.SearchSpace/FrmMain.cs`

```csharp
﻿using System;
using System.Collections.Generic;
using System.Windows.Forms;
using VIZCore3DX.NET.Data;

namespace VIZCore3DX.NET.SearchSpace
{
    public partial class FrmMain : Form
    {
        /// <summary>
        /// VIZCore3DX.NET Control
        /// </summary>
        private VIZCore3DX.NET.VIZCore3DXControl vizcore3dx { get; set; }

        /// <summary>
        /// 결과 업데이트 중인지 여부
        /// </summary>
        private bool _isResultUpdating = false;

        /// <summary>
        /// 검색된 결과 리스트
        /// </summary>
        private List<Node> searchResult = new List<Node>();

        /// <summary>
        /// 바운드 박스 
        /// </summary>
        private BoundBox3D BoundingBox;

        public FrmMain()
        {
            InitializeComponent();

            VIZCore3DX.NET.ModuleInitializer.Run();

            // VIZCore3DX.NET Control 생성 및 초기화
            vizcore3dx = new VIZCore3DXControl();
            vizcore3dx.Dock = DockStyle.Fill;

            vizcore3dx.OnInitializedVIZCore3DX += VIZCore3D_OnInitializedVIZCore3D;

            splitContainer2.Panel1.Controls.Add(vizcore3dx);

            InitializeVIZCore3DXEvent();

            // 바운드 박스 초기화
            BoundingBox = new BoundBox3D();
        }

        private void VIZCore3D_OnInitializedVIZCore3D(object sender, EventArgs e)
        {
            // ================================================================
            // Example
            // ================================================================
            // 라이선스 파일을 통한 인증
            //vizcore3dx.License.LicenseFile("C:\\Temp\\VIZCore3DX.NET.lic");

            // 라이선스 서버를 통한 인증
            //vizcore3dx.License.LicenseServer("127.0.0.1", 8901);


            // ================================================================
            // License
            // ================================================================
            VIZCore3DX.NET.Data.LicenseResults result = vizcore3dx.License.LicenseFile("C:\\License\\VIZCore3DX.NET.lic");
            if (result != VIZCore3DX.NET.Data.LicenseResults.SUCCESS)
            {
                MessageBox.Show(string.Format("LICENSE CODE : {0}", result.ToString()), "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            InitializeVIZCore3DX();
            //InitializeVIZCore3DXEvent();
        }

        private void InitializeVIZCore3DX()
        {
            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 차단
            // ================================================================
            vizcore3dx.BeginUpdate();

            // ================================================================
            // 설정 - 툴바
            // ================================================================
            vizcore3dx.ToolbarMain.Visible = true;
            vizcore3dx.ToolbarNote.Visible = false;
            vizcore3dx.ToolbarMeasure.Visible = false;
            vizcore3dx.ToolbarSection.Visible = false;
            vizcore3dx.ToolbarSnapshot.Visible = false;

            // ================================================================
            // 설정 - Body 유형 보기 옵션
            // ================================================================
            vizcore3dx.Model.EnableBody = true;

            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 재시작
            // ================================================================
            vizcore3dx.EndUpdate();

        }

        /// <summary>
        /// 이벤트 초기화
        /// </summary>
        private void InitializeVIZCore3DXEvent()
        {
            // 영역 선택 완료 이벤트
            vizcore3dx.View.OnSelectionBoxCreateFinished += (isSuccess) =>
            {
                if (isSuccess) SetBoundingBox(vizcore3dx.View.SelectSpatialSpace);
                else MessageBox.Show("선택 실패 !!!");
            };
        }

        /// <summary>
        /// 모델 열기
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void btnOpenModel_Click(object sender, EventArgs e)
        {
            // 모델 다이얼로그 통해 열기
            vizcore3dx.Model.OpenFileDialog();
        }

        /// <summary>
        /// 검색 버튼
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnSearch_Click(object sender, EventArgs e)
        {
            _isResultUpdating = true;

            vizcore3dx.ShowWaitForm();

            gvResult.SuspendLayout();
            gvResult.Rows.Clear();
            vizcore3dx.Object3D.Select(Object3dSelectionModes.DESELECT_ALL);

            // 검색 옵션에 따른 검색
            if (ckFullyContained.Checked)
            {
                // 바운드 박스 기준 분할
                //  vizcore3dx.Object3D.SplitMesh(BoundingBox);
                // 완전히 포함된 개체 검색
                searchResult = vizcore3dx.Object3D.FromZone(BoundingBox, BoundBoxSearchOption.FullyContained, false, true);
            }
            else if (ckIncludingPart.Checked)
            {
                // 걸쳐있는 개체 포함 검색
                searchResult = vizcore3dx.Object3D.FromZone(BoundingBox, BoundBoxSearchOption.IncludingPart, false, true);
            }
            else if (ckIncludingPartOnly.Checked)
            {
                // 걸쳐있는 개체만 검색
                searchResult = vizcore3dx.Object3D.FromZone(BoundingBox, BoundBoxSearchOption.IncludingPartOnly, false, true);
            }

            gvResult.RowCount = searchResult.Count;

            gvResult.ClearSelection();
            gvResult.CurrentCell = null;
            gvResult.ResumeLayout();

            // 검색된 개체 선택 및 X-Ray 모드 설정
            vizcore3dx.View.XRay.Enable = true;
            vizcore3dx.View.XRay.ColorType = XRayColorTypes.OBJECT_COLOR;
            vizcore3dx.View.XRay.Select(searchResult, true);

            vizcore3dx.CloseWaitForm();

            _isResultUpdating = false;
        }

        private void SetBoundingBox(Data.BoundBox3D boundingBox)
        {
            if (boundingBox == null) return;
            if (vizcore3dx.SelectionBox.Items.Count > 0) return;

            // 바운드 박스 설정
            BoundingBox = boundingBox;

            if (!BoundingBox.IsValid()) return;

            numMinX.Value = (decimal)boundingBox.MinX;
            numMinY.Value = (decimal)boundingBox.MinY;
            numMinZ.Value = (decimal)boundingBox.MinZ;

            numMaxX.Value = (decimal)boundingBox.MaxX;
            numMaxY.Value = (decimal)boundingBox.MaxY;
            numMaxZ.Value = (decimal)boundingBox.MaxZ;

            // Selection Box 추가
            vizcore3dx.SelectionBox.Add(BoundingBox, System.Drawing.Color.FromArgb(100, 192, 192, 192), System.Drawing.Color.Black, "");
        }

        /// <summary>
        /// 바운드 박스 설정 
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnSetBoundbox_Click(object sender, EventArgs e)
        {
            gvResult.Rows.Clear();
            gvResult.ClearSelection();
            vizcore3dx.View.XRay.Enable = false;

            // 선택 박스 초기화
            vizcore3dx.SelectionBox.Clear();

            // 영역 설정
            vizcore3dx.View.GetSelectSpatialSpace();
        }

        private void gvResult_CellValueChanged(object sender, DataGridViewCellValueEventArgs e)
        {
            if (searchResult.Count == 0) return;

            // 현재 그리드 행(Row)에 해당하는 원본 데이터 아이템 추출
            var resultItem = searchResult[e.RowIndex];

            switch (e.ColumnIndex)
            {
                case 0: // Entity ID
                    e.Value = resultItem.EntityID.ToString();
                    break;

                case 1: // Index
                    e.Value = resultItem.Index.ToString();
                    break;

                case 2: // Node Name
                    var node = vizcore3dx.Object3D.GetNodes(resultItem.EntityID, resultItem.Index);
                    e.Value = (node != null) ? node.NodeName : "";
                    break;

                default:
                    break;
            }
        }

        /// <summary>
        /// 체크박스 변경 이벤트 (검색 옵션)
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void CheckedChanged(object sender, EventArgs e)
        {
            if (((CheckBox)sender).Checked)
            {
                if (sender == ckFullyContained)
                {
                    ckIncludingPart.Checked = false;
                    ckIncludingPartOnly.Checked = false;
                }
                else if (sender == ckIncludingPart)
                {
                    ckFullyContained.Checked = false;
                    ckIncludingPartOnly.Checked = false;
                }
                else if (sender == ckIncludingPartOnly)
                {
                    ckFullyContained.Checked = false;
                    ckIncludingPart.Checked = false;
                }
            }
        }

        /// <summary>
        /// 검색 결과 선택 변경 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void gvResult_SelectionChanged(object sender, EventArgs e)
        {
            if (gvResult.SelectedRows.Count == 0) return;
            if (_isResultUpdating) return;

            int rowIndex = gvResult.SelectedRows[0].Index;

            if (rowIndex >= 0 && rowIndex < searchResult.Count)
            {
                Node item = searchResult[rowIndex] as Node;

                if (item != null)
                {
                    vizcore3dx.Object3D.Select(Object3dSelectionModes.DESELECT_ALL);
                    vizcore3dx.Object3D.Select(item, true);
                }
            }

        }

        /// <summary>
        /// 검색 결과 내보내기
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnExport_Click(object sender, EventArgs e)
        {
            // 바운드 박스 외부 개체 삭제
            vizcore3dx.BeginUpdate();
            vizcore3dx.Object3D.Select(searchResult, true);
            vizcore3dx.Object3D.Select(Object3dSelectionModes.INVERT_SELECTION);
            List<Node> nodes = vizcore3dx.Object3D.FromFilter(Object3dFilter.SELECTED_ALL);
            vizcore3dx.Object3D.Delete(nodes);
            vizcore3dx.EndUpdate();

            // VIZX 형식으로 저장
            bool result = vizcore3dx.Model.SaveAsVIZX("C:\\Temp\\SearchSpace.vizx");
            if (result == false) return;

            // 모델 닫기
            vizcore3dx.Model.Close();

            // 저장한 파일 다시 열기
            vizcore3dx.View.XRay.Enable = false;
            vizcore3dx.Model.Open("C:\\Temp\\SearchSpace.vizx");
        }
    }
}
```

---

## 4. VIZCore3DX.NET.SelectByBox_IncludeAssembly

**Path:** `WinForms/VIZCore3DX.NET.SelectByBox_IncludeAssembly/FrmMain.cs`

```csharp
﻿using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using VIZCore3DX.NET.Data;

namespace VIZCore3DX.NET.SelectByBox_IncludeAssembly
{
    public partial class FrmMain : Form
    {
        public VIZCore3DX.NET.VIZCore3DXControl vizcore3dx { get; set; }

        public FrmMain()
        {
            InitializeComponent();

            VIZCore3DX.NET.ModuleInitializer.Run();

            vizcore3dx = new VIZCore3DXControl();
            vizcore3dx.Dock = DockStyle.Fill;

            vizcore3dx.OnInitializedVIZCore3DX += VIZCore3D_OnInitializedVIZCore3D;

            splitContainer1.Panel2.Controls.Add(vizcore3dx);
        }

        private void VIZCore3D_OnInitializedVIZCore3D(object sender, EventArgs e)
        {
            // ================================================================
            // Example
            // ================================================================
            // 라이선스 파일을 통한 인증
            //vizcore3dx.License.LicenseFile("C:\\Temp\\VIZCore3DX.NET.lic");

            // 라이선스 서버를 통한 인증
            VIZCore3DX.NET.Data.LicenseResults result = vizcore3dx.License.LicenseServer("192.168.100.252", 8901);


            // ================================================================
            // License
            // ================================================================
            // VIZCore3DX.NET.Data.LicenseResults result = vizcore3dx.License.LicenseFile("C:\\License\\VIZCore3DX.NET.lic");
            if (result != VIZCore3DX.NET.Data.LicenseResults.SUCCESS)
            {
                MessageBox.Show(string.Format("LICENSE CODE : {0}", result.ToString()), "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            InitializeVIZCore3DX();
        }

        private void InitializeVIZCore3DX()
        {
            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 차단
            // ================================================================
            vizcore3dx.BeginUpdate();

            // ================================================================
            // 설정 - 툴바
            // ================================================================
            vizcore3dx.ToolbarMain.Visible = true;
            vizcore3dx.ToolbarNote.Visible = false;
            vizcore3dx.ToolbarMeasure.Visible = false;
            vizcore3dx.ToolbarSection.Visible = false;
            vizcore3dx.ToolbarSnapshot.Visible = false;

            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 재시작
            // ================================================================
            vizcore3dx.EndUpdate();
        }

        private void btnOpenModel_Click(object sender, EventArgs e)
        {
            OpenFileDialog dlg = new OpenFileDialog();
            dlg.Filter = vizcore3dx.Model.OpenFilter;
            if (dlg.ShowDialog() != DialogResult.OK) return;

            vizcore3dx.Model.Open(dlg.FileName);
        }

        private void btnAddModels_Click(object sender, EventArgs e)
        {
            OpenFileDialog dlg = new OpenFileDialog();
            dlg.Filter = vizcore3dx.Model.OpenFilter;
            dlg.Multiselect = true;
            if (dlg.ShowDialog() != DialogResult.OK) return;

            vizcore3dx.Model.Add(dlg.FileNames);
        }

        private void btnCloseModel_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.Model.Close();
        }
        private void btnSelectByBox_Click(object sender, EventArgs e)
        {
            vizcore3dx.Object3D.SelectByBox(VIZCore3DX.NET.Data.Object3DSelectionBoxModes.MULTI);
        }
        private void btnSelectedAll_Click(object sender, EventArgs e)
        {
            List<VIZCore3DX.NET.Data.Node> selectedNode = vizcore3dx.Object3D.FromFilter(VIZCore3DX.NET.Data.Object3dFilter.SELECTED_ALL);

            resultGrid.DataSource = selectedNode;
            resultGrid.AutoSizeColumnsMode = DataGridViewAutoSizeColumnsMode.Fill;

            MessageBox.Show("조회된 노드 수 : " + selectedNode.Count + "개");
        }

        private void btnIncludeAssembly_Click(object sender, EventArgs e)
        {
            List<VIZCore3DX.NET.Data.Node> selectedNode = vizcore3dx.Object3D.FromFilter(VIZCore3DX.NET.Data.Object3dFilter.SELECTED_ALL); // selectByBox로 선택한 PART 노드
            List<VIZCore3DX.NET.Data.Node> fullNode = vizcore3dx.Object3D.FromFilter(VIZCore3DX.NET.Data.Object3dFilter.ALL); // 모델의 전체 노드

            var mapFull = fullNode.ToDictionary(n => n.Index); // 전체 노드의 Index Dictionary

            var resultList = new List<Node>(selectedNode); // 결과 리스트
            var resultSet = new HashSet<int>(selectedNode.Select(x => x.Index)); // 중복 방지용 HashSet

            var queue = new Queue<Node>(); // 상위 탐색 큐
            var childCounts = new Dictionary<int, int>(); // 자식노드 개수

            foreach (var node in selectedNode) // [Step 1] 선택된 노드(PART)들의 부모 노드 찾기
            {
                // 딕셔너리에서 바로 Index로 부모 조회
                if (mapFull.TryGetValue(node.ParentIndex, out Node parent))
                {
                    if (resultSet.Add(parent.Index))
                    {
                        resultList.Add(parent);
                        queue.Enqueue(parent);
                    }
                }
            }

            while (queue.Count > 0) // [Step 2] 모든 자식이 있는 경우 상위 노드(Assembly) 찾기
            {
                var child = queue.Dequeue();

                if (mapFull.TryGetValue(child.ParentIndex, out Node parent))
                {
                    if (!childCounts.ContainsKey(parent.Index))
                        childCounts[parent.Index] = 0;

                    childCounts[parent.Index]++;

                    if (childCounts[parent.Index] == parent.ChildCount)
                    {
                        if (resultSet.Add(parent.Index))
                        {
                            resultList.Add(parent);
                            queue.Enqueue(parent);
                        }
                    }
                }
            }

            resultList.Sort((a, b) => a.Index.CompareTo(b.Index)); // Index 기준으로 리스트 정렬

            resultGrid.DataSource = resultList;
            resultGrid.AutoSizeColumnsMode = DataGridViewAutoSizeColumnsMode.Fill;

            MessageBox.Show("조회된 노드 수 : " + resultList.Count + "개");
        }
    }
}
```

---

## 5. VIZCore3DX.NET.Clash

**Path:** `WinForms/VIZCore3DX.NET.Clash/FrmMain.cs`

```csharp
﻿using System;
using System.Collections.Generic;
using System.Drawing;
using System.Windows.Forms;
using VIZCore3DX.NET.Data;
using static VIZCore3DX.NET.Data.ClashTestResultItem;

namespace VIZCore3DX.NET.ClashTest
{
    public partial class FrmMain : Form
    {
        /// <summary>
        /// VIZCore3DX.NET Control
        /// </summary>
        public VIZCore3DX.NET.VIZCore3DXControl vizcore3dx { get; set; }

        /// <summary>
        /// Clash test
        /// </summary>
        VIZCore3DX.NET.Data.ClashTest clash { get; set; }

        /// <summary>
        /// 필터링 된 결과 리스트
        /// </summary>
        private List<ClashTestResultItem> _filteredResultItems = new List<ClashTestResultItem>();

        /// <summary>
        /// 노드 이름 캐시
        /// </summary>
        private Dictionary<Node, string> _nodeNameCache = new Dictionary<Node, string>();

        /// <summary>
        /// 결과 리스트 갱신 중 여부
        /// </summary>
        private bool _isResultUpdating = false;

        /// <summary>
        /// Clash Test 진행 중 여부
        /// </summary>
        private bool _isClashTestMode = false;

        /// <summary>
        /// Clash Test 결과 리스트
        /// </summary>
        List<VIZCore3DX.NET.Data.ClashTestResultItem> resultItems = new List<VIZCore3DX.NET.Data.ClashTestResultItem>();

        /// <summary>
        /// Group A, B 노드 리스트
        /// </summary>
        List<Data.Node> nodesA = new List<Data.Node>();
        List<Data.Node> nodesB = new List<Data.Node>();

        /// <summary>
        /// 테스트 ID, 간섭 결과 Dictionary
        /// </summary>
        public Dictionary<int, List<VIZCore3DX.NET.Data.ClashTestResultItem>> dicResult = new Dictionary<int, List<VIZCore3DX.NET.Data.ClashTestResultItem>>();

        public FrmMain()
        {
            InitializeComponent();

            VIZCore3DX.NET.ModuleInitializer.Run();

            vizcore3dx = new VIZCore3DXControl();
            vizcore3dx.Dock = DockStyle.Fill;

            vizcore3dx.OnInitializedVIZCore3DX += VIZCore3D_OnInitializedVIZCore3D;

            splitContainer2.Panel1.Controls.Add(vizcore3dx);

            InitializeVIZCore3DXEvent();

        }

        private void VIZCore3D_OnInitializedVIZCore3D(object sender, EventArgs e)
        {
            // ================================================================
            // Example
            // ================================================================
            // 라이선스 파일을 통한 인증
            //vizcore3dx.License.LicenseFile("C:\\Temp\\VIZCore3DX.NET.lic");

            // 라이선스 서버를 통한 인증
            //vizcore3dx.License.LicenseServer("127.0.0.1", 8901);


            // ================================================================
            // License
            // ================================================================
            VIZCore3DX.NET.Data.LicenseResults result = vizcore3dx.License.LicenseFile("C:\\License\\VIZCore3DX.NET.lic");
            if (result != VIZCore3DX.NET.Data.LicenseResults.SUCCESS)
            {
                MessageBox.Show(string.Format("LICENSE CODE : {0}", result.ToString()), "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            InitializeVIZCore3DX();
            //InitializeVIZCore3DXEvent();
        }

        private void InitializeVIZCore3DX()
        {
            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 차단
            // ================================================================
            vizcore3dx.BeginUpdate();

            // ================================================================
            // 설정 - 툴바
            // ================================================================
            vizcore3dx.ToolbarMain.Visible = true;
            vizcore3dx.ToolbarNote.Visible = false;
            vizcore3dx.ToolbarMeasure.Visible = false;
            vizcore3dx.ToolbarSection.Visible = false;
            vizcore3dx.ToolbarSnapshot.Visible = false;

            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 재시작
            // ================================================================
            vizcore3dx.EndUpdate();

            cbClashTestKind.SelectedIndex = 0;
        }

        private void InitializeVIZCore3DXEvent()
        {
            // Clash Test 완료 이벤트
            vizcore3dx.Clash.OnClashTestFinishedEvent += Clash_OnClashTestFinishedEvent;
        }

        /// <summary>
        /// 모델 열기
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void btnOpenModel_Click(object sender, EventArgs e)
        {
            // 모델 다이얼로그 통해 열기
            vizcore3dx.Model.OpenFileDialog();
        }

        /// <summary>
        /// Cash Test 그룹 A 설정
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void btnAddGroupA_Click(object sender, EventArgs e)
        {
            List<VIZCore3DX.NET.Data.Node> nodes = vizcore3dx.Object3D.FromFilter(Data.Object3dFilter.SELECTED_TOP);

            if (nodes.Count == 0)
            {
                MessageBox.Show("선택된 항목이 없습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            nodesA = nodes;

            MessageBox.Show("선택된 모델을 그룹에 설정 하였습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Information);

            vizcore3dx.Object3D.Select(Data.Object3dSelectionModes.DESELECT_ALL);
        }

        /// <summary>
        /// Clash Test 그룹 B 설정
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void btnAddGroupB_Click(object sender, EventArgs e)
        {
            List<VIZCore3DX.NET.Data.Node> nodes = vizcore3dx.Object3D.FromFilter(Data.Object3dFilter.SELECTED_TOP);

            if (nodes.Count == 0)
            {
                MessageBox.Show("선택된 항목이 없습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            nodesB = nodes;

            MessageBox.Show("선택된 모델을 그룹에 설정 하였습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Information);

            vizcore3dx.Object3D.Select(Data.Object3dSelectionModes.DESELECT_ALL);
        }

        /// <summary>
        /// Clash Test 추가
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void btnAdd_Click(object sender, EventArgs e)
        {
            clash = new VIZCore3DX.NET.Data.ClashTest();

            if (cbClashTestKind.SelectedIndex == 0)
            {
                clash.TestKind = VIZCore3DX.NET.Data.ClashTest.ClashTestKind.GROUP_VS_GROUP;
            }
            else if (cbClashTestKind.SelectedIndex == 1)
            {
                clash.TestKind = VIZCore3DX.NET.Data.ClashTest.ClashTestKind.SELECTED_MODEL_VS_OTHER;
            }

            clash.GroupA.AddRange(nodesA);
            clash.GroupB.AddRange(nodesB);

            clash.UseClearanceValue = ckUseClearanceValue.Checked;
            clash.ClearanceValue = (float)numClearanceValue.Value;
            clash.UseRangeValue = ckUseRangeValue.Checked;
            clash.RangeValue = (float)numRangeValue.Value;
            clash.PenetrationTolerance = (float)numPenetrationTolerance.Value;

            vizcore3dx.Clash.IsAssembly = true; // True : Assembly, False : Part

            if (clash.GroupA.Count == 0 || clash.GroupB.Count == 0)
            {
                MessageBox.Show("간섭검사 그룹이 설정되지 않았습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            bool result = vizcore3dx.Clash.Add(clash);

            if (result == false)
            {
                MessageBox.Show("간섭검사 추가에 실패하였습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            if (!cbClashTestId.Items.Contains(clash.ID))
            {
                cbClashTestId.Items.Add(clash.ID);
                MessageBox.Show("간섭검사 추가에 성공하였습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Information);

                cbClashTestId.SelectedIndex = cbClashTestId.Items.Count - 1;
            }
        }

        /// <summary>
        /// Clash Test 삭제
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void btnDelete_Click(object sender, EventArgs e)
        {
            if (cbClashTestId.Items.Count == 0) return;
            if (dicResult.Count == 0) return;

            foreach (var dic in dicResult)
            {
                if (dic.Key == Convert.ToInt32(cbClashTestId.SelectedItem))
                {
                    dicResult.Remove(dic.Key);
                    break;
                }
            }

            foreach (var item in vizcore3dx.Clash.Items)
            {
                if (item.ID == Convert.ToInt32(cbClashTestId.SelectedItem))
                {
                    vizcore3dx.Clash.Delete(item);
                    break;
                }
            }

            int bNum = Convert.ToInt32(cbClashTestId.SelectedIndex) - 1;

            cbClashTestId.Items.Remove(cbClashTestId.SelectedItem);

            // Clash Test가 모두 삭제되었을 경우
            if (bNum < 0)
            {
                cbClashTestId.Text = "";

                _isClashTestMode = false;

                vizcore3dx.Clash.ClearResultSymbol();
                vizcore3dx.View.ResetView();

                List<Node> nodes = vizcore3dx.Object3D.FromFilter(Object3dFilter.ROOT);
                vizcore3dx.Object3D.Color.RestoreAll();

            }
            else
            {
                cbClashTestId.SelectedIndex = bNum;
            }
        }

        /// <summary>
        /// Clash Test 시작
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void btnStart_Click(object sender, EventArgs e)
        {
            if (!cbClashTestId.Items.Contains(clash.ID)) return;

            vizcore3dx.Clash.ClearResultSymbol();

            if (_isClashTestMode)
            {
                MessageBox.Show("간섭검사 진행 중에는 실행할 수 없습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            _isClashTestMode = true;

            _nodeNameCache.Clear();

            // 간섭검사 수행
            bool result = vizcore3dx.Clash.PerformInterferenceCheck(clash.ID);

            if (result == false)
            {
                MessageBox.Show("간섭검사 수행에 실패하였습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }
        }

        /// <summary>
        /// Clash Test 종료
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void btnExit_Click(object sender, EventArgs e)
        {
            if (!_isClashTestMode) return;

            _isClashTestMode = false;

            vizcore3dx.Clash.ClearResultSymbol();
            vizcore3dx.View.ResetView();

            List<Node> nodes = vizcore3dx.Object3D.FromFilter(Object3dFilter.ROOT);
            vizcore3dx.Object3D.Color.RestoreAll();
        }


        private void cbClashTestKind_SelectedIndexChanged(object sender, EventArgs e)
        {
            if (cbClashTestKind.SelectedIndex == 0)
            {
                btnAddGroupB.Enabled = true;
            }
            else if (cbClashTestKind.SelectedIndex == 1)
            {
                btnAddGroupB.Enabled = false;
            }
        }


        /// <summary>
        /// Clash Test 완료 이벤트
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void Clash_OnClashTestFinishedEvent(object sender, VIZCore3DX.NET.Event.EventManager.ClashEventArgs e)
        {
            _nodeNameCache.Clear();

            MessageBox.Show(
                string.Format("Clash Test Completed. : {0} / {1}"
                , e.ID
                , clash.ElapsedTimeString)
                , "VIZCore3DX.NET.ClashTest"
                , MessageBoxButtons.OK, MessageBoxIcon.Information
                );

            bool resultDataKind = false; // True : Assembly, False : Part

            {
                resultItems = vizcore3dx.Clash.GetResultItem(
                    clash
                    , resultDataKind == true
                    ? VIZCore3DX.NET.Manager.ClashManager.ResultGroupingOptions.ASSEMBLY
                    : VIZCore3DX.NET.Manager.ClashManager.ResultGroupingOptions.PART
                    );
            }

            vizcore3dx.Clash.ShowResultSymbol(clash.ID, Color.FromArgb(20, 225, 0, 0), Color.FromArgb(50, 0, 0, 225), true, true, true);

            if (!dicResult.ContainsKey(e.ID))
            {
                dicResult.Add(e.ID, resultItems);
            }

            UpdateResultList(resultItems);
        }

        /// <summary>
        /// Clash Test 결과 리스트 갱신
        /// </summary>
        /// <param name="resultItems"></param>
        private void UpdateResultList(List<VIZCore3DX.NET.Data.ClashTestResultItem> resultItems)
        {
            _isResultUpdating = true;

            datagridviewInterferenceResult.SuspendLayout();
            datagridviewInterferenceResult.Rows.Clear();

            _filteredResultItems.Clear();

            foreach (var item in resultItems)
            {
                switch (item.ResultKind)
                {
                    case ClashResultKind.CLEARANCE:
                        if (!ckClearance.Checked)
                            continue;
                        break;

                    case ClashResultKind.PROXIMITY:
                        if (!ckProximity.Checked)
                            continue;
                        break;

                    case ClashResultKind.CONTACT:
                        if (!ckContact.Checked)
                            continue;
                        break;

                    case ClashResultKind.PENETRATION:
                        if (!ckClash.Checked)
                            continue;
                        break;

                    case ClashResultKind.IDENTITY:
                        if (!ckIdentity.Checked)
                            continue;
                        break;
                }

                _filteredResultItems.Add(item);
            }

            datagridviewInterferenceResult.RowCount = _filteredResultItems.Count;

            datagridviewInterferenceResult.ClearSelection();
            datagridviewInterferenceResult.CurrentCell = null;
            datagridviewInterferenceResult.ResumeLayout();

            _isResultUpdating = false;
        }

        /// <summary>
        /// Clash Test 결과 리스트의 셀 값
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void datagridviewInterferenceResult_CellValueNeeded(object sender, DataGridViewCellValueEventArgs e)
        {
            if (_filteredResultItems.Count == 0)
                return;

            if (_isResultUpdating)
                return;

            var resultItem = _filteredResultItems[e.RowIndex];
            switch (e.ColumnIndex)
            {
                case 0:
                    e.Value = GetNodeName(resultItem.NodeA);
                    break;

                case 1:
                    e.Value = GetNodeName(resultItem.NodeB);
                    break;

                case 2:
                    switch (resultItem.ResultKind)
                    {
                        case ClashResultKind.CLEARANCE:
                            e.Value = "여유";
                            break;

                        case ClashResultKind.PROXIMITY:
                            e.Value = "근접";
                            break;

                        case ClashResultKind.CONTACT:
                            e.Value = "접촉";
                            break;

                        case ClashResultKind.PENETRATION:
                            e.Value = "충돌";
                            break;

                        case ClashResultKind.IDENTITY:
                            e.Value = "동일";
                            break;
                    }
                    break;

                case 3:
                    e.Value = resultItem.Distance.ToString("0.#######");
                    break;

                case 4:
                    e.Value = resultItem.Position1.ToString();
                    break;

                case 5:
                    e.Value = resultItem.Direction.ToString();
                    break;
            }
        }

        /// <summary>
        /// 노드 이름 반환
        /// </summary>
        /// <param name="node"></param>
        /// <returns></returns>
        private string GetNodeName(Node node)
        {
            if (_nodeNameCache.ContainsKey(node))
                return _nodeNameCache[node];

            if (node.Kind == NodeKind.BODY)
                _nodeNameCache[node] = node.GetParent().NodeName + "-Body";
            else
                _nodeNameCache[node] = node.NodeName;

            return _nodeNameCache[node];
        }

        /// <summary>
        /// 선택된 Clash Test ID 결과 리스트 상에 갱신 
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void checkInterferenceStatus_CheckedChanged(object sender, EventArgs e)
        {
            foreach (var dic in dicResult)
            {
                if (dic.Key == Convert.ToInt32(cbClashTestId.SelectedItem))
                {
                    UpdateResultList(dic.Value);
                    return;
                }
            }

        }

        private void datagridviewInterferenceResult_SelectionChanged(object sender, EventArgs e)
        {
            if (datagridviewInterferenceResult.SelectedRows.Count == 0) return;

            if (_isResultUpdating)
                return;

            int rowIndex = datagridviewInterferenceResult.SelectedRows[0].Index;

            if (rowIndex >= 0 && rowIndex < _filteredResultItems.Count)
            {
                ClashTestResultItem item = _filteredResultItems[rowIndex] as ClashTestResultItem;

                if (item != null)
                {
                    //vizcore3dx.View.ResetView();
                    vizcore3dx.Clash.ClearResultSymbol();
                    vizcore3dx.Clash.ShowResultSymbol(clash.ID, item, Color.FromArgb(100, 255, 0, 0), Color.FromArgb(100, 0, 0255), true, true, true);
                    vizcore3dx.View.FlyToBoundingBox(item.Position1, item.Position2);
                }
            }
        }
    }
}
```

---

## 6. VIZCore3DX.NET.ClashTest_MoveTest

**Path:** `WinForms/VIZCore3DX.NET.ClashTest_MoveTest/FrmMain.cs`

```csharp
﻿using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using VIZCore3DX.NET.Data;
using static VIZCore3DX.NET.Data.ClashTestResultItem;
using static VIZCore3DX.NET.Manager.ClashManager;

namespace VIZCore3DX.NET.ClashTest_MoveTest
{
    public partial class FrmMain : Form
    {
        public VIZCore3DX.NET.VIZCore3DXControl vizcore3dx { get; set; }

        /// <summary>
        /// Clash test
        /// </summary>
        VIZCore3DX.NET.Data.ClashTest clash { get; set; }

        /// <summary>
        /// 노드 이름 캐시
        /// </summary>
        private Dictionary<Node, string> _nodeNameCache = new Dictionary<Node, string>();

        /// <summary>
        /// Clash Test 진행 중 여부
        /// </summary>
        private bool _isClashTestMode = false;

        /// <summary>
        /// Group A, B 노드 리스트
        /// </summary>
        List<Data.Node> nodesA = new List<Data.Node>();
        List<Data.Node> nodesB = new List<Data.Node>();

        /// <summary>
        /// 테스트 ID, 이동 간섭 Path Dictionary
        /// </summary>
        public Dictionary<int, List<VIZCore3DX.NET.Data.ClashMoveTestItem>> dicPath = new Dictionary<int, List<VIZCore3DX.NET.Data.ClashMoveTestItem>>();

        /// <summary>
        /// 테스트 ID, 간섭 결과 Dictionary
        /// </summary>
        public Dictionary<int, List<VIZCore3DX.NET.Data.ClashTestResultItem>> dicResult = new Dictionary<int, List<VIZCore3DX.NET.Data.ClashTestResultItem>>();

        /// <summary>
        /// 그리드 뷰 순번
        /// </summary>
        private int gridCount;

        public FrmMain()
        {
            InitializeComponent();

            VIZCore3DX.NET.ModuleInitializer.Run();

            vizcore3dx = new VIZCore3DXControl();
            vizcore3dx.Dock = DockStyle.Fill;

            vizcore3dx.OnInitializedVIZCore3DX += VIZCore3D_OnInitializedVIZCore3DX;

            splitContainer2.Panel1.Controls.Add(vizcore3dx);
        }

        private void VIZCore3D_OnInitializedVIZCore3DX(object sender, EventArgs e)
        {
            // ================================================================
            // License
            // ================================================================

            // 라이선스 파일을 통한 인증
            // vizcore3dx.License.LicenseFile("C:\\Temp\\VIZCore3DX.NET.lic");

            // VIZCore3DX.NET.Data.LicenseResults result = vizcore3dx.License.LicenseFile("C:\\License\\VIZCore3DX.NET.lic");

            // 라이선스 서버를 통한 인증
            VIZCore3DX.NET.Data.LicenseResults result = vizcore3dx.License.LicenseServer("192.168.100.252", 8901);


            if (result != VIZCore3DX.NET.Data.LicenseResults.SUCCESS)
            {
                MessageBox.Show(string.Format("LICENSE CODE : {0}", result.ToString()), "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            InitializeVIZCore3DX();
        }

        private void InitializeVIZCore3DX()
        {
            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 차단
            // ================================================================
            vizcore3dx.BeginUpdate();

            // ================================================================
            // 설정 - 툴바
            // ================================================================
            vizcore3dx.ToolbarMain.Visible = true;
            vizcore3dx.ToolbarNote.Visible = false;
            vizcore3dx.ToolbarMeasure.Visible = false;
            vizcore3dx.ToolbarSection.Visible = false;
            vizcore3dx.ToolbarSnapshot.Visible = false;

            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 재시작
            // ================================================================
            vizcore3dx.EndUpdate();
        }

        private void btnOpenModel_Click(object sender, EventArgs e)
        {
            OpenFileDialog dlg = new OpenFileDialog();
            dlg.Filter = vizcore3dx.Model.OpenFilter;
            if (dlg.ShowDialog() != DialogResult.OK) return;

            vizcore3dx.Model.Open(dlg.FileName);
        }

        private void btnAddModels_Click(object sender, EventArgs e)
        {
            OpenFileDialog dlg = new OpenFileDialog();
            dlg.Filter = vizcore3dx.Model.OpenFilter;
            dlg.Multiselect = true;
            if (dlg.ShowDialog() != DialogResult.OK) return;

            vizcore3dx.Model.Add(dlg.FileNames);
        }

        private void btnCloseModel_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.Model.Close();
        }

        /// <summary>
        /// Clash Test 그룹 A 설정
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void btnAddGroupA_Click(object sender, EventArgs e)
        {
            List<VIZCore3DX.NET.Data.Node> nodes = vizcore3dx.Object3D.FromFilter(Data.Object3dFilter.SELECTED_TOP);

            if (nodes.Count == 0)
            {
                MessageBox.Show("선택된 항목이 없습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            // 여기서 지정한 nodesA는 간접 검사 추가 시 GroupA에 할당 됩니다.
            nodesA = nodes;

            nodesA[0].SetColor(Color.Black);

            MessageBox.Show("선택된 모델을 그룹에 설정 하였습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Information);

            vizcore3dx.Object3D.Select(Data.Object3dSelectionModes.DESELECT_ALL);
        }

        /// <summary>
        /// Clash Test 그룹 B 설정
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void btnAddGroupB_Click(object sender, EventArgs e)
        {
            List<VIZCore3DX.NET.Data.Node> nodes = vizcore3dx.Object3D.FromFilter(Data.Object3dFilter.SELECTED_TOP);

            if (nodes.Count == 0)
            {
                MessageBox.Show("선택된 항목이 없습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            // 여기서 지정한 nodesB는 간접 검사 추가 시 GroupB에 할당 됩니다.
            nodesB = nodes;

            nodesB[0].SetColor(Color.Green);

            MessageBox.Show("선택된 모델을 그룹에 설정 하였습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Information);

            vizcore3dx.Object3D.Select(Data.Object3dSelectionModes.DESELECT_ALL);
        }

        /// <summary>
        /// Clash Test 추가
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void btnAdd_Click(object sender, EventArgs e)
        {
            // 간접 검사 추가
            clash = new VIZCore3DX.NET.Data.ClashTest();

            // 이동 간섭이므로 GROUP_VS_MOVING_GROUP으로 간섭 종류 설정
            clash.TestKind = VIZCore3DX.NET.Data.ClashTest.ClashTestKind.GROUP_VS_MOVING_GROUP;

            // GroupA와 GroupB(이동할 그룹) 설정
            clash.GroupA.AddRange(nodesA);
            clash.GroupB.AddRange(nodesB);

            // 이동간섭 옵션들에 따라 설정
            clash.UseClearanceValue = ckUseClearanceValue.Checked;
            clash.ClearanceValue = (float)numClearanceValue.Value;
            clash.UseRangeValue = ckUseRangeValue.Checked;
            clash.RangeValue = (float)numRangeValue.Value;
            clash.PenetrationTolerance = (float)numPenetrationTolerance.Value;

            // 결과 유형이 파트인지 어셈블리인지 설정
            vizcore3dx.Clash.IsAssembly = true; // True : Assembly, False : Part

            if (clash.GroupA.Count == 0 || clash.GroupB.Count == 0)
            {
                MessageBox.Show("간섭검사 그룹이 설정되지 않았습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            bool result = vizcore3dx.Clash.Add(clash);

            if (result == false)
            {
                MessageBox.Show("간섭검사 추가에 실패하였습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            if (!cbClashTestId.Items.Contains(clash.ID))
            {
                cbClashTestId.Items.Add(clash.ID);
                MessageBox.Show("간섭검사 추가에 성공하였습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Information);

                cbClashTestId.SelectedIndex = cbClashTestId.Items.Count - 1;
            }
        }

        /// <summary>
        /// Clash Test 삭제
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void btnDelete_Click(object sender, EventArgs e)
        {
            if (cbClashTestId.Items.Count == 0) return;
            if (dicResult.Count == 0) return;

            foreach (var dic in dicResult)
            {
                if (dic.Key == Convert.ToInt32(cbClashTestId.SelectedItem))
                {
                    dicResult.Remove(dic.Key);
                    break;
                }
            }

            foreach (var item in vizcore3dx.Clash.Items)
            {
                if (item.ID == Convert.ToInt32(cbClashTestId.SelectedItem))
                {
                    vizcore3dx.Clash.Delete(item);
                    break;
                }
            }

            int bNum = Convert.ToInt32(cbClashTestId.SelectedIndex) - 1;

            cbClashTestId.Items.Remove(cbClashTestId.SelectedItem);

            // Clash Test가 모두 삭제되었을 경우
            if (bNum < 0)
            {
                cbClashTestId.Text = "";

                _isClashTestMode = false;

                vizcore3dx.Clash.ClearResultSymbol();
                vizcore3dx.View.ResetView();

                List<Node> nodes = vizcore3dx.Object3D.FromFilter(Object3dFilter.ROOT);
                vizcore3dx.Object3D.Color.RestoreAll();
            }
            else
            {
                cbClashTestId.SelectedIndex = bNum;
            }
        }

        /// <summary>
        /// Clash Test 시작
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private async void btnStart_Click(object sender, EventArgs e)
        {
            // 간섭검사 결과를 그룹화 하기 위한 옵션 ( 파트 or 어셈블리 )
            ResultGroupingOptions resultGroupingOptions;

            if (!cbClashTestId.Items.Contains(clash.ID)) return;
            if (clash.MoveTest == null) return;

            vizcore3dx.Clash.ClearResultSymbol();

            if (_isClashTestMode)
            {
                MessageBox.Show("간섭검사 진행 중에는 실행할 수 없습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            _isClashTestMode = true;

            _nodeNameCache.Clear();

            if (rbResultGroupingAssy.Checked) resultGroupingOptions = ResultGroupingOptions.ASSEMBLY;
            else resultGroupingOptions = ResultGroupingOptions.PART;

            // 이동 간섭 검사가 끝났을 때 실행하는 이벤트 ( 결과 보여주기 등 )
            vizcore3dx.Clash.OnClashMoveTestReportFinished += Clash_OnClashMoveTestReportFinished;

            // 간섭검사 수행
            bool result = await vizcore3dx.Clash.PerformInterferenceCheck(clash.ID, resultGroupingOptions);

            if (result == false)
            {
                MessageBox.Show("간섭검사 수행에 실패하였습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }
        }

        /// <summary>
        /// Clash Test Clear
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void btnClear_Click(object sender, EventArgs e)
        {
            if (_isClashTestMode) return;

            _isClashTestMode = false;

            vizcore3dx.Clash.ClearResultSymbol();
            clash.GroupB[0].ResetTransform();
            vizcore3dx.Clash.Clear();
            vizcore3dx.View.ResetView();
            cbClashTestId.Items.Clear();

            datagridviewInterferencePath.Rows.Clear();
            datagridviewInterferenceResult.Rows.Clear();

            List<Node> nodes = vizcore3dx.Object3D.FromFilter(Object3dFilter.ROOT);
            vizcore3dx.Object3D.Color.RestoreAll();
        }
        
        /// <summary>
        /// 이동 간섭 최종 완료 이벤트
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Event Args</param>
        private void Clash_OnClashMoveTestReportFinished(object sender, VIZCore3DX.NET.Event.EventManager.ClashEventArgs e)
        {
            // 이동 간섭 검사가 완료되면 결과를 보여줍니다.
            vizcore3dx.Clash.ShowResultSymbol(clash.ID, true, true);

            _nodeNameCache.Clear();

            // 이동 간섭 검사 경로를 그리드 뷰에 넣어줍니다.
            UpdatePathGridView();

            // 간섭검사가 끝났으므로 false로 변경
            _isClashTestMode = false;
        }

        /// <summary>
        /// Clash Test Path 그리드 뷰 갱신
        /// </summary>
        /// <param name="pathItems"></param>
        private void UpdatePathGridView()
        {
            // 이동 경로 데이터 그리드 뷰 설정
            datagridviewInterferencePath.AutoGenerateColumns = false;
            datagridviewInterferencePath.Rows.Clear();

            // 이동 경로를 문자열 배열에 추가
            for (int i = 0; i < clash.MoveTest.Count; i++) {
                string[] row = new string[] {
                    clash.MoveTest[i].TestID.ToString(),
                    clash.MoveTest[i].ID.ToString(),
                    clash.MoveTest[i].Distance.ToString(),
                    clash.MoveTest[i].Angle.ToString(),
                    clash.MoveTest[i].Matrix.ToString(),
                    clash.MoveTest[i].MoveTestResult.Count.ToString()
                };

                // 이동 경로 그리드뷰에 해당 배열 삽입
                int rowIndex = datagridviewInterferencePath.Rows.Add(row);

                // 이동 경로 순번(ID)를 가져올 수 있게 Tag에 해당 ID를 등록
                datagridviewInterferencePath.Rows[rowIndex].Tag = clash.MoveTest[i].ID;
            }
        }
        private void datagridviewInterferencePath_SelectionChanged(object sender, EventArgs e)
        {
            gridCount = 1;
            // 선택된 행이 하나라도 있는지 확인
            if (datagridviewInterferencePath.SelectedRows.Count > 0)
            {
                DataGridViewRow selectedRow = datagridviewInterferencePath.SelectedRows[0];

                // Tag에 저장해둔 ID 값을 가져옴 (null 체크 필요)
                if (selectedRow.Tag != null)
                {
                    var selectedID = selectedRow.Tag;

                    UpdateResultGridView(selectedID);
                }
            }
        }

        /// <summary>
        /// 선택된 경로에 알맞는 결과 그리드 뷰 갱신
        /// </summary>
        /// <param name="pathId"></param>
        private void UpdateResultGridView(object id)
        {
            // 결과 데이터 그리드 뷰 설정
            datagridviewInterferenceResult.Rows.Clear();
            vizcore3dx.Clash.ClearResultSymbol();

            int filterID = (int)id;

            // 선택된 패스에 맞는 결과데이터를 찾아서 item 변수에 넣어줍니다.
            var item = clash.MoveTest.Find(x => x.ID == filterID);

            // 찾는 ID가 없으면 함수 종료
            if (item == null) return;

            // 선택된 이동 경로 항목의 위치로 Group B를 이동
            clash.GroupB[0].Transform(item.Matrix);

            // 간섭검사 결과 명칭을 치환
            foreach (var result in item.MoveTestResult)
            {
                bool filter = false;
                string state = "";

                switch (result.ResultKind)
                {
                    case ClashResultKind.CLEARANCE:
                        if (!ckClearance.Checked)
                        {
                            filter = true;
                            continue;
                        }
                        state = "여유";
                        break;

                    case ClashResultKind.PROXIMITY:
                        if (!ckProximity.Checked)
                        {
                            filter = true;
                            continue;
                        }
                        state = "근접";
                        break;

                    case ClashResultKind.CONTACT:
                        if (!ckProximity.Checked)
                        {
                            filter = true;
                            continue;
                        }
                        state = "접촉";
                        break;

                    case ClashResultKind.PENETRATION:
                        if (!ckClash.Checked)
                        {
                            filter = true;
                            continue;
                        }
                        state = "충돌";
                        break;

                    case ClashResultKind.IDENTITY:
                        if (!ckIdentity.Checked)
                        {
                            filter = true;
                            continue;
                        }
                        state = "동일";
                        break;
                }

                if (filter) continue;

                // 이동 경로 항목에 대한 결과 값들을 담을 변수
                string groupA = GetNodeName(result.NodeA);
                string groupB = GetNodeName(result.NodeB);
                string distance = result.Distance.ToString("0.#######");
                string position = result.Position1.ToString();
                string direction = result.Direction.ToString();

                // 결과값들을 담을 문자열 배열
                string[] row = new string[] {
                    gridCount++.ToString(),
                    groupA,
                    groupB,
                    state,
                    distance,
                    position,
                    direction
                };

                // 알맞는 결과값들을 데이터 그리드에 삽입
                datagridviewInterferenceResult.Rows.Add(row);

                // 선택된 이동경로에 저장된 결과 심볼을 보여줌
                vizcore3dx.Clash.ShowResultSymbol(clash.ID, result, true, true);
            }
        }

        /// <summary>
        /// 노드 이름 반환
        /// </summary>
        /// <param name="node"></param>
        /// <returns></returns>
        private string GetNodeName(Node node)
        {
            if (_nodeNameCache.ContainsKey(node))
                return _nodeNameCache[node];

            if (node.Kind == NodeKind.BODY)
                _nodeNameCache[node] = node.GetParent().NodeName + "-Body";
            else
                _nodeNameCache[node] = node.NodeName;

            return _nodeNameCache[node];
        }

        private void btnPathAdd_Click(object sender, EventArgs e)
        {
            if (clash == null) return;

            // 이동 검사 경로를 설정합니다.
            vizcore3dx.Clash.AddTestPath(clash,
                new Vector3D((float)numDistanceX.Value, (float)numDistanceY.Value, (float)numDistanceZ.Value),
                (float)numDegreeX.Value, (float)numDegreeY.Value, (float)numDegreeZ.Value);

            MessageBox.Show("이동 Path 추가 완료했습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Information);
        }

        private void btnPathClear_Click(object sender, EventArgs e)
        {
            // 이동 검사 경로를 Clear 합니다.
            vizcore3dx.Clash.ClearTestPath(clash);

            MessageBox.Show("이동 Path 전체 삭제 완료했습니다.", "VIZCore3DX.NET.ClashTest", MessageBoxButtons.OK, MessageBoxIcon.Information);
        }

        private void btnViewAllResult_Click(object sender, EventArgs e)
        {
            if (clash == null) return;

            // Group B의 위치를 초기화
            clash.GroupB[0].ResetTransform();
            // 선택한 ID에 해당하는 간섭검사 결과를 보여줍니다.
            vizcore3dx.Clash.ShowResultSymbol(clash.ID, true, true);
        }
    }
}
```

---

## 7. VIZCore3DX.NET.SectionBoxControl

**Path:** `WinForms/VIZCore3DX.NET.SectionBoxControl/Form1.cs`

```csharp
﻿using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using VIZCore3DX.NET.Data;
using VIZCore3DX.NET.Event;

namespace VIZCore3DX.NET.SectionBoxControl
{
    public partial class Form1: Form
    {
        /// <summary>
        /// VIZCore3DX.NET Control
        /// </summary>
        public VIZCore3DX.NET.VIZCore3DXControl vizcore3dx { get; set; }

        /// <summary>
        /// Section 정보
        /// </summary>
        public VIZCore3DX.NET.Data.SectionItem Section { get; set; }

        public Form1()
        {
            InitializeComponent();

            // VIZCore3DX Module Init
            VIZCore3DX.NET.ModuleInitializer.Run();
            vizcore3dx = new VIZCore3DXControl();
            vizcore3dx.Dock = DockStyle.Fill;
            vizcore3dx.OnInitializedVIZCore3DX += VIZCore3D_OnInitializedVIZCore3D;

            // Panel Control Add
            splitContainer1.Panel2.Controls.Add(vizcore3dx);
        }

        private void VIZCore3D_OnInitializedVIZCore3D(object sender, EventArgs e)
        {
            // 라이선스 서버를 통한 인증
            vizcore3dx.License.LicenseServer("192.168.0.215", 8901);

            InitializeVIZCore3DXEvent();
        }

        /// <summary>
        /// VIZCore3DX.NET 전역 이벤트 초기화
        /// </summary>
        private void InitializeVIZCore3DXEvent()
        {
            // Section 관련 이벤트
            vizcore3dx.Section.OnSectionEvent += VIZCore3DX_OnSectionEvent;
        }

        /// <summary>
        /// Section Box Control 이벤트
        /// 링크 참고 https://softhills.net/SHDC/VIZCore3DX.NET/Help/html/E_VIZCore3DX_NET_Manager_SectionManager_OnSectionEvent.htm
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void VIZCore3DX_OnSectionEvent(object sender, EventManager.SectionEventArgs e)
        {
            // Section Box 이동 이벤트
            if (e.EventType == Manager.SectionManager.EventType.Moved)
            {
                // Section Box의 바운드 박스(사이즈) 정보 가져오기 
                VIZCore3DX.NET.Data.BoundBox3D bbox = e.Section.BoundBox;

                // Min 값
                txtMinX.Text = bbox.MinX.ToString();
                txtMinY.Text = bbox.MinY.ToString();
                txtMinZ.Text = bbox.MinZ.ToString();
                
                // Max 값
                txtMaxX.Text = bbox.MaxX.ToString();
                txtMaxY.Text = bbox.MaxY.ToString();
                txtMaxZ.Text = bbox.MaxZ.ToString();
            }
        }

        /// <summary>
        /// 모델 오픈 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnOpenModel_Click(object sender, EventArgs e)
        {
            // 모델 다이얼로그 통해 열기
            vizcore3dx.Model.OpenFileDialog();
        }

        /// <summary>
        /// Section Box Add 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnAddBox_Click(object sender, EventArgs e)
        {
            // 모델 오픈 검증
            if (vizcore3dx.Model.IsOpen() == false) return;

            NewSectionBox();
        }

        /// <summary>
        /// Section Box Show 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnBoxShow_Click(object sender, EventArgs e)
        {
            // 모델 오픈 및 Section 검증
            if (vizcore3dx.Model.IsOpen() == false || Section == null) return;

            // Section Box 보이기
            vizcore3dx.Section.Show(Section, true);
        }

        /// <summary>
        /// Section Box Hide 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnBoxHide_Click(object sender, EventArgs e)
        {
            // 모델 오픈 및 Section 검증
            if (vizcore3dx.Model.IsOpen() == false || Section == null) return;

            // Section Box 숨기기
            vizcore3dx.Section.Show(Section, false);
        }

        /// <summary>
        /// Section Box Reset 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnBoxReset_Click(object sender, EventArgs e)
        {
            // 모델 오픈 및 Section 검증
            if (vizcore3dx.Model.IsOpen() == false || Section == null) return;

            // Section 삭제 후 재생성
            vizcore3dx.Section.Delete(Section);
            NewSectionBox();
        }

        /// <summary>
        /// Section Box Min Resize 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnMinResize_Click(object sender, EventArgs e)
        {
            // 모델 오픈 및 Section 검증
            if (vizcore3dx.Model.IsOpen() == false || Section == null) return;

            // Section Box의 바운드 박스(사이즈) 정보 가져오기 
            VIZCore3DX.NET.Data.BoundBox3D bbox = Section.BoundBox;
            
            // Min 값 지정 하여 Section Box 반영
            bbox.MinX = Convert.ToSingle(txtMinX.Text);
            bbox.MinY = Convert.ToSingle(txtMinY.Text);
            bbox.MinZ = Convert.ToSingle(txtMinZ.Text);

            vizcore3dx.Section.SetBoxSize(Section.ID, bbox);
            vizcore3dx.Update();
        }

        /// <summary>
        /// Section Box Max Resize 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnMaxResize_Click(object sender, EventArgs e)
        {
            // 모델 오픈 및 Section 검증
            if (vizcore3dx.Model.IsOpen() == false || Section == null) return;

            // Section Box의 바운드 박스(사이즈) 정보 가져오기 
            VIZCore3DX.NET.Data.BoundBox3D bbox = Section.BoundBox;

            // Min 값 지정 하여 Section Box 반영
            bbox.MaxX = Convert.ToSingle(txtMaxX.Text);
            bbox.MaxY = Convert.ToSingle(txtMaxY.Text);
            bbox.MaxZ = Convert.ToSingle(txtMaxZ.Text);

            vizcore3dx.Section.SetBoxSize(Section.ID, bbox);
            vizcore3dx.Update();
        }

        /// <summary>
        /// Section Box Min X Offset 증가 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnMinMoveX_P_Click(object sender, EventArgs e)
        {
            MoveOffset(SectionPlanePositionType.XMin, txtMinX, txtMoveMinOffset, true);
        }

        /// <summary>
        /// Section Box Min X Offset 감소 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnMinMoveX_M_Click(object sender, EventArgs e)
        {
            MoveOffset(SectionPlanePositionType.XMin, txtMinX, txtMoveMinOffset, false);
        }

        /// <summary>
        /// Section Box Min Y Offset 증가 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnMinMoveY_P_Click(object sender, EventArgs e)
        {
            MoveOffset(SectionPlanePositionType.YMin, txtMinY, txtMoveMinOffset, true);
        }

        /// <summary>
        /// Section Box Min Y Offset 감소 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnMinMoveY_M_Click(object sender, EventArgs e)
        {
            MoveOffset(SectionPlanePositionType.YMin, txtMinY, txtMoveMinOffset, false);
        }

        /// <summary>
        /// Section Box Min Z Offset 증가 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnMinMoveZ_P_Click(object sender, EventArgs e)
        {
            MoveOffset(SectionPlanePositionType.ZMin, txtMinZ, txtMoveMinOffset, true);
        }

        /// <summary>
        /// Section Box Min Z Offset 감소 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnMinMoveZ_M_Click(object sender, EventArgs e)
        {
            MoveOffset(SectionPlanePositionType.ZMin, txtMinZ, txtMoveMinOffset, false);
        }

        /// <summary>
        /// Section Box Max X Offset 증가 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnMaxMoveX_P_Click(object sender, EventArgs e)
        {
            MoveOffset(SectionPlanePositionType.XMax, txtMaxX, txtMoveMaxOffset, true);
        }

        /// <summary>
        /// Section Box Max X Offset 감소 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnMaxMoveX_M_Click(object sender, EventArgs e)
        {
            MoveOffset(SectionPlanePositionType.XMax, txtMaxX, txtMoveMaxOffset, false);
        }

        /// <summary>
        /// Section Box Max Y Offset 증가 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnMaxMoveY_P_Click(object sender, EventArgs e)
        {
            MoveOffset(SectionPlanePositionType.YMax, txtMaxY, txtMoveMaxOffset, true);
        }

        /// <summary>
        /// Section Box Max Y Offset 감소 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnMaxMoveY_M_Click(object sender, EventArgs e)
        {
            MoveOffset(SectionPlanePositionType.YMax, txtMaxY, txtMoveMaxOffset, false);
        }

        /// <summary>
        /// Section Box Max Z Offset 증가 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnMaxMoveZ_P_Click(object sender, EventArgs e)
        {
            MoveOffset(SectionPlanePositionType.ZMax, txtMaxZ, txtMoveMaxOffset, true);
        }

        /// <summary>
        /// Section Box Max Z Offset 감소 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnMaxMoveZ_M_Click(object sender, EventArgs e)
        {
            MoveOffset(SectionPlanePositionType.ZMax, txtMaxZ, txtMoveMaxOffset, false);
        }


        /// <summary>
        /// Section Box Min/Max Offset 이동 함수
        /// </summary>
        /// <param name="planeType">이동할 Section 방향 (XMin, XMax, YMin, YMax 등)</param>
        /// <param name="minMaxValue">현재 위치 값을 표시하는 TextBox</param>
        /// <param name="offsetValue">적용 할 offset TextBox</param>
        /// <param name="increase">true = 증가, false = 감소</param>
        private void MoveOffset(SectionPlanePositionType planeType, TextBox minMaxValue, TextBox offsetValue, bool increase)
        {
            // 모델 오픈 및 Section 검증
            if (vizcore3dx.Model.IsOpen() == false || Section == null) return;

            // offset 값 가져오기
            float offset = Convert.ToSingle(offsetValue.Text);

            // 현재 Min/Max 값 가져오기
            float current = Convert.ToSingle(minMaxValue.Text);

            // 증가 또는 감소 연산
            current += increase ? offset : -offset;

            // 값 적용
            minMaxValue.Text = current.ToString();
            vizcore3dx.Section.SetBoxPlaneSize(Section.ID, planeType, current);
            vizcore3dx.Update();
        }


        /// <summary>
        /// Section Box 새로 생성
        /// </summary>
        private void NewSectionBox()
        {
            // Section Box 추가
            Section = vizcore3dx.Section.AddBox();

            // Section Box의 바운드 박스(사이즈) 정보 가져오기 
            VIZCore3DX.NET.Data.BoundBox3D bbox = Section.BoundBox;

            // Min 값
            txtMinX.Text = bbox.MinX.ToString();
            txtMinY.Text = bbox.MinY.ToString();
            txtMinZ.Text = bbox.MinZ.ToString();

            // Max 값
            txtMaxX.Text = bbox.MaxX.ToString();
            txtMaxY.Text = bbox.MaxY.ToString();
            txtMaxZ.Text = bbox.MaxZ.ToString();

            // View 업데이트
            vizcore3dx.Update();
        }

    }
}
```

---

## 8. VIZCore3DX.NET.SectionBoxSize

**Path:** `WinForms/VIZCore3DX.NET.SectionBoxSize/FrmMain.cs`

```csharp
﻿using System;
using System.Collections.Generic;
using System.Windows.Forms;
using VIZCore3DX.NET.Data;
using VIZCore3DX.NET.Event;
using VIZCore3DX.NET.Manager;
using static VIZCore3DX.NET.Manager.SectionManager;

namespace VIZCore3DX.NET.SectionBoxSize
{
    public partial class FrmMain : Form
    {
        public VIZCore3DX.NET.VIZCore3DXControl vizcore3dx { get; set; }

        public VIZCore3DX.NET.Data.SectionItem Section { get; set; }

        private bool isScroll = false;

        public FrmMain()
        {
            InitializeComponent();

            VIZCore3DX.NET.ModuleInitializer.Run();

            vizcore3dx = new VIZCore3DXControl();
            vizcore3dx.Dock = DockStyle.Fill;

            vizcore3dx.OnInitializedVIZCore3DX += VIZCore3D_OnInitializedVIZCore3D;

            splitContainer1.Panel2.Controls.Add(vizcore3dx);
        }

        private void VIZCore3D_OnInitializedVIZCore3D(object sender, EventArgs e)
        {
            // ================================================================
            // Example
            // ================================================================
            // 라이선스 파일을 통한 인증
            //vizcore3dx.License.LicenseFile("C:\\Temp\\VIZCore3DX.NET.lic");

            // 라이선스 서버를 통한 인증
            //vizcore3dx.License.LicenseServer("127.0.0.1", 8901);


            // ================================================================
            // License
            // ================================================================
            VIZCore3DX.NET.Data.LicenseResults result = vizcore3dx.License.LicenseFile("C:\\License\\VIZCore3DX.NET.lic");
            if (result != VIZCore3DX.NET.Data.LicenseResults.SUCCESS)
            {
                MessageBox.Show(string.Format("LICENSE CODE : {0}", result.ToString()), "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            InitializeVIZCore3DX();
            InitializeVIZCore3DXEvent();
        }

        private void InitializeVIZCore3DX()
        {
            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 차단
            // ================================================================
            vizcore3dx.BeginUpdate();

            // ================================================================
            // 설정 - 툴바
            // ================================================================
            vizcore3dx.ToolbarMain.Visible = true;
            vizcore3dx.ToolbarNote.Visible = false;
            vizcore3dx.ToolbarMeasure.Visible = false;
            vizcore3dx.ToolbarSection.Visible = false;
            vizcore3dx.ToolbarSnapshot.Visible = false;

            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 재시작
            // ================================================================
            vizcore3dx.EndUpdate();
        }
        private void InitializeVIZCore3DXEvent()
        {
            vizcore3dx.Section.OnSectionEvent += VIZCore3DX_OnSectionEvent;
        }

        private void VIZCore3DX_OnSectionEvent(object sender, Event.EventManager.SectionEventArgs e)
        {
            if(e.EventType == EventType.Moved)
            {
                if (isScroll)
                {
                   
                }
                else
                {
                    vizcore3dx.Frame.GridSpace = e.Section.BoundBox;

                    BoundBox3D box = e.Section.BoundBox;

                    cbMinX.SelectedIndexChanged -= new System.EventHandler(cbMinX_SelectedIndexChanged);
                    cbMinY.SelectedIndexChanged -= new System.EventHandler(cbMinY_SelectedIndexChanged);
                    cbMinZ.SelectedIndexChanged -= new System.EventHandler(cbMinZ_SelectedIndexChanged);

                    cbMaxX.SelectedIndexChanged -= new System.EventHandler(cbMaxX_SelectedIndexChanged);
                    cbMaxY.SelectedIndexChanged -= new System.EventHandler(cbMaxY_SelectedIndexChanged);
                    cbMaxZ.SelectedIndexChanged -= new System.EventHandler(cbMaxZ_SelectedIndexChanged);

                    tbMinX.Scroll -= new System.EventHandler(tbMinX_Scroll);
                    tbMinY.Scroll -= new System.EventHandler(tbMinY_Scroll);
                    tbMinZ.Scroll -= new System.EventHandler(tbMinZ_Scroll);

                    tbMaxX.Scroll -= new System.EventHandler(tbMaxX_Scroll);
                    tbMaxY.Scroll -= new System.EventHandler(tbMaxY_Scroll);
                    tbMaxZ.Scroll -= new System.EventHandler(tbMaxZ_Scroll);

                    int MinX = Convert.ToInt32(box.MinX);
                    if(MinX < tbMinX.Minimum)
                    {
                        tbMinX.Value = tbMinX.Minimum;
                    }
                    else if (MinX > tbMinX.Maximum)
                    {
                        tbMinX.Value = tbMinX.Maximum;
                    } else
                    {
                        tbMinX.Value = MinX;

                    }
                    cbMinX.Text = GetFrameLabel(VIZCore3DX.NET.Data.Axis.X, tbMinX.Value);

                    int MaxX = Convert.ToInt32(box.MaxX);
                    if (MaxX < tbMaxX.Minimum)
                    {
                        tbMaxX.Value = tbMaxX.Minimum;
                    }
                    else if (MaxX > tbMaxX.Maximum)
                    {
                        tbMaxX.Value = tbMaxX.Maximum;
                    }
                    else
                    {
                        tbMaxX.Value = MaxX;

                    }
                    cbMaxX.Text = GetFrameLabel(VIZCore3DX.NET.Data.Axis.X, tbMaxX.Value);

                    int MinY = Convert.ToInt32(box.MinY);
                    if (MinY < tbMinY.Minimum)
                    {
                        tbMinY.Value = tbMinY.Minimum;
                    }
                    else if (MinY > tbMinY.Maximum)
                    {
                        tbMinY.Value = tbMinY.Maximum;
                    }
                    else
                    {
                        tbMinY.Value = MinY;

                    }
                    cbMinY.Text = GetFrameLabel(VIZCore3DX.NET.Data.Axis.Y, tbMinY.Value);

                    int MaxY = Convert.ToInt32(box.MaxY);
                    if (MaxY < tbMaxY.Minimum)
                    {
                        tbMaxY.Value = tbMaxY.Minimum;
                    }
                    else if (MaxY > tbMaxY.Maximum)
                    {
                        tbMaxY.Value = tbMaxY.Maximum;
                    }
                    else
                    {
                        tbMaxY.Value = MaxY;

                    }
                    cbMaxY.Text = GetFrameLabel(VIZCore3DX.NET.Data.Axis.Y, tbMaxY.Value);

                    int MinZ = Convert.ToInt32(box.MinZ);
                    if (MinZ < tbMinZ.Minimum)
                    {
                        tbMinZ.Value = tbMinZ.Minimum;
                    }
                    else if (MinZ > tbMinZ.Maximum)
                    {
                        tbMinZ.Value = tbMinZ.Maximum;
                    }
                    else
                    {
                        tbMinZ.Value = MinZ;

                    }
                    cbMinZ.Text = GetFrameLabel(VIZCore3DX.NET.Data.Axis.Z, tbMinZ.Value);

                    int MaxZ = Convert.ToInt32(box.MaxZ);
                    if (MaxZ < tbMaxZ.Minimum)
                    {
                        tbMaxZ.Value = tbMaxZ.Minimum;
                    }
                    else if (MaxZ > tbMinZ.Maximum)
                    {
                        tbMaxZ.Value = tbMaxZ.Maximum;
                    }
                    else
                    {
                        tbMaxZ.Value = MaxZ;

                    }
                    cbMaxZ.Text = GetFrameLabel(VIZCore3DX.NET.Data.Axis.Z, tbMaxZ.Value);

                    cbMinX.SelectedIndexChanged += new System.EventHandler(cbMinX_SelectedIndexChanged);
                    cbMinY.SelectedIndexChanged += new System.EventHandler(cbMinY_SelectedIndexChanged);
                    cbMinZ.SelectedIndexChanged += new System.EventHandler(cbMinZ_SelectedIndexChanged);

                    cbMaxX.SelectedIndexChanged += new System.EventHandler(cbMaxX_SelectedIndexChanged);
                    cbMaxY.SelectedIndexChanged += new System.EventHandler(cbMaxY_SelectedIndexChanged);
                    cbMaxZ.SelectedIndexChanged += new System.EventHandler(cbMaxZ_SelectedIndexChanged);

                    tbMinX.Scroll += new System.EventHandler(tbMinX_Scroll);
                    tbMinY.Scroll += new System.EventHandler(tbMinY_Scroll);
                    tbMinZ.Scroll += new System.EventHandler(tbMinZ_Scroll);

                    tbMaxX.Scroll += new System.EventHandler(tbMaxX_Scroll);
                    tbMaxY.Scroll += new System.EventHandler(tbMaxY_Scroll);
                    tbMaxZ.Scroll += new System.EventHandler(tbMaxZ_Scroll);

                    vizcore3dx.Update();
                }
            }
        }

        private void btnOpenModel_Click(object sender, EventArgs e)
        {
            vizcore3dx.Model.OpenFileDialog();
        }

        private void btnOpenFrame_Click(object sender, EventArgs e)
        {
            vizcore3dx.Frame.OpenFileDialog();
        }

        private void btnAddSectionBox_Click(object sender, EventArgs e)
        {

            Section = vizcore3dx.Section.AddBox(false);
            VIZCore3DX.NET.Data.BoundBox3D box = Section.BoundBox;

            cbMinX.SelectedIndexChanged -= new System.EventHandler(cbMinX_SelectedIndexChanged);
            cbMinY.SelectedIndexChanged -= new System.EventHandler(cbMinY_SelectedIndexChanged);
            cbMinZ.SelectedIndexChanged -= new System.EventHandler(cbMinZ_SelectedIndexChanged);

            cbMaxX.SelectedIndexChanged -= new System.EventHandler(cbMaxX_SelectedIndexChanged);
            cbMaxY.SelectedIndexChanged -= new System.EventHandler(cbMaxY_SelectedIndexChanged);
            cbMaxZ.SelectedIndexChanged -= new System.EventHandler(cbMaxZ_SelectedIndexChanged);

            tbMinX.Scroll -= new System.EventHandler(tbMinX_Scroll);
            tbMinY.Scroll -= new System.EventHandler(tbMinY_Scroll);
            tbMinZ.Scroll -= new System.EventHandler(tbMinZ_Scroll);

            tbMaxX.Scroll -= new System.EventHandler(tbMaxX_Scroll);
            tbMaxY.Scroll -= new System.EventHandler(tbMaxY_Scroll);
            tbMaxZ.Scroll -= new System.EventHandler(tbMaxZ_Scroll);


            tbMinX.Minimum = tbMaxX.Minimum = Convert.ToInt32(box.MinX);
            tbMinX.Maximum = tbMaxX.Maximum = Convert.ToInt32(box.MaxX);
            tbMinX.Value = tbMinX.Minimum;
            tbMaxX.Value = tbMaxX.Maximum;

            tbMinY.Minimum = tbMaxY.Minimum = Convert.ToInt32(box.MinY);
            tbMinY.Maximum = tbMaxY.Maximum = Convert.ToInt32(box.MaxY);
            tbMinY.Value = tbMinY.Minimum;
            tbMaxY.Value = tbMaxY.Maximum;

            tbMinZ.Minimum = tbMaxZ.Minimum = Convert.ToInt32(box.MinZ);
            tbMinZ.Maximum = tbMaxZ.Maximum = Convert.ToInt32(box.MaxZ);
            tbMinZ.Value = tbMinZ.Minimum;
            tbMaxZ.Value = tbMaxZ.Maximum;

            if (vizcore3dx.Frame.HasFrame == true)
            {
                List<VIZCore3DX.NET.Data.FrameItem> xItems = vizcore3dx.Frame.GetGridItems(VIZCore3DX.NET.Data.Axis.X);

                for (int i = 0; i < xItems.Count; i++)
                {
                    int position = GetFramePosition(VIZCore3DX.NET.Data.Axis.X, xItems[i].ToString());
                    if (position < (box.MinX - 0)) continue;
                    if ((box.MaxX + 0) < position) continue;

                    cbMinX.Items.Add(xItems[i].LabelStr);
                    cbMaxX.Items.Add(xItems[i].LabelStr);
                }

                cbMinX.Text = cbMinX.Items[0].ToString();
                cbMaxX.Text = cbMaxX.Items[cbMaxX.Items.Count - 1].ToString();

                List<VIZCore3DX.NET.Data.FrameItem> yItems = vizcore3dx.Frame.GetGridItems(VIZCore3DX.NET.Data.Axis.Y);

                for (int i = 0; i < yItems.Count; i++)
                {
                    int position = GetFramePosition(VIZCore3DX.NET.Data.Axis.Y, yItems[i].ToString());
                    if (position < (box.MinY - 0)) continue;
                    if ((box.MaxY + 0) < position) continue;

                    cbMinY.Items.Add(yItems[i].LabelStr);
                    cbMaxY.Items.Add(yItems[i].LabelStr);
                }

                cbMinY.Text = cbMinY.Items[0].ToString();
                cbMaxY.Text = cbMaxY.Items[cbMaxY.Items.Count - 1].ToString();

                List<VIZCore3DX.NET.Data.FrameItem> zItems = vizcore3dx.Frame.GetGridItems(VIZCore3DX.NET.Data.Axis.Z);

                for (int i = 0; i < zItems.Count; i++)
                {
                    int position = GetFramePosition(VIZCore3DX.NET.Data.Axis.Z, zItems[i].ToString());
                    if (position < (box.MinZ - 0)) continue;
                    if ((box.MaxZ + 0) < position) continue;

                    cbMinZ.Items.Add(zItems[i].LabelStr);
                    cbMaxZ.Items.Add(zItems[i].LabelStr);
                }

                cbMinZ.Text = cbMinZ.Items[0].ToString();
                cbMaxZ.Text = cbMaxZ.Items[cbMaxZ.Items.Count - 1].ToString();
            }

            cbMinX.SelectedIndexChanged += new System.EventHandler(cbMinX_SelectedIndexChanged);
            cbMinY.SelectedIndexChanged += new System.EventHandler(cbMinY_SelectedIndexChanged);
            cbMinZ.SelectedIndexChanged += new System.EventHandler(cbMinZ_SelectedIndexChanged);

            cbMaxX.SelectedIndexChanged += new System.EventHandler(cbMaxX_SelectedIndexChanged);
            cbMaxY.SelectedIndexChanged += new System.EventHandler(cbMaxY_SelectedIndexChanged);
            cbMaxZ.SelectedIndexChanged += new System.EventHandler(cbMaxZ_SelectedIndexChanged);

            tbMinX.Scroll += new System.EventHandler(tbMinX_Scroll);
            tbMinY.Scroll += new System.EventHandler(tbMinY_Scroll);
            tbMinZ.Scroll += new System.EventHandler(tbMinZ_Scroll);

            tbMaxX.Scroll += new System.EventHandler(tbMaxX_Scroll);
            tbMaxY.Scroll += new System.EventHandler(tbMaxY_Scroll);
            tbMaxZ.Scroll += new System.EventHandler(tbMaxZ_Scroll);

            vizcore3dx.Frame.GridSpaceMode = GridSpaceMode.Fixed;
            vizcore3dx.Frame.GridSpace = vizcore3dx.Section.Sections[0].BoundBox;
            vizcore3dx.Update();
        }

        private void UpdateSectionBoxSize(SectionPlanePositionType type)
        {
            if (Section == null) return;
            float position = 0f;
            switch (type)
            {
                case SectionPlanePositionType.XMin:
                    position = tbMinX.Value;
                    vizcore3dx.Section.SetBoxPlaneSize(Section.ID, type, position);
                    break;
                case SectionPlanePositionType.XMax:
                    position = tbMaxX.Value;
                    vizcore3dx.Section.SetBoxPlaneSize(Section.ID, type, position);
                    break;
                case SectionPlanePositionType.YMin:
                    position = tbMinY.Value;
                    vizcore3dx.Section.SetBoxPlaneSize(Section.ID, type, position);
                    break;
                case SectionPlanePositionType.YMax:
                    position = tbMaxY.Value;
                    vizcore3dx.Section.SetBoxPlaneSize(Section.ID, type, position);
                    break;
                case SectionPlanePositionType.ZMin:
                    position = tbMinZ.Value;
                    vizcore3dx.Section.SetBoxPlaneSize(Section.ID, type, position);
                    break;
                case SectionPlanePositionType.ZMax:
                    position = tbMaxZ.Value;
                    vizcore3dx.Section.SetBoxPlaneSize(Section.ID, type, position);
                    break;
            }
        }

        private int GetFramePosition(VIZCore3DX.NET.Data.Axis axis, string frame)
        {
            VIZCore3DX.NET.Data.FramePosition fp = vizcore3dx.Frame.GetPosition(axis, frame);
            if (fp.ValidData == false) return 0;
            else return Convert.ToInt32(fp.Position);
        }

        private string GetFrameLabel(VIZCore3DX.NET.Data.Axis axis, int position)
        {
            VIZCore3DX.NET.Data.FrameItem fi = vizcore3dx.Frame.GetSnap(axis, position);
            string str = fi.LabelStr;
            if (str == "0") return String.Empty;
            else return str;
        }

        private void tbMinX_Scroll(object sender, EventArgs e)
        {
            isScroll = true;
            cbMinX.SelectedIndexChanged -= new System.EventHandler(cbMinX_SelectedIndexChanged);
            cbMinX.Text = GetFrameLabel(VIZCore3DX.NET.Data.Axis.X, tbMinX.Value);
            cbMinX.SelectedIndexChanged += new System.EventHandler(cbMinX_SelectedIndexChanged);

            UpdateSectionBoxSize(SectionPlanePositionType.XMin);
        }

        private void tbMaxX_Scroll(object sender, EventArgs e)
        {
            isScroll = true;
            cbMaxX.SelectedIndexChanged -= new System.EventHandler(cbMaxX_SelectedIndexChanged);
            cbMaxX.Text = GetFrameLabel(VIZCore3DX.NET.Data.Axis.X, tbMaxX.Value);
            cbMaxX.SelectedIndexChanged += new System.EventHandler(cbMaxX_SelectedIndexChanged);

            UpdateSectionBoxSize(SectionPlanePositionType.XMax);
        }

        private void tbMinY_Scroll(object sender, EventArgs e)
        {
            isScroll = true;
            cbMinY.SelectedIndexChanged -= new System.EventHandler(cbMinY_SelectedIndexChanged);
            cbMinY.Text = GetFrameLabel(VIZCore3DX.NET.Data.Axis.Y, tbMinY.Value);
            cbMinY.SelectedIndexChanged += new System.EventHandler(cbMinY_SelectedIndexChanged);

            UpdateSectionBoxSize(SectionPlanePositionType.YMin);
        }

        private void tbMaxY_Scroll(object sender, EventArgs e)
        {
            isScroll = true;
            cbMaxY.SelectedIndexChanged -= new System.EventHandler(cbMaxY_SelectedIndexChanged);
            cbMaxY.Text = GetFrameLabel(VIZCore3DX.NET.Data.Axis.Y, tbMaxY.Value);
            cbMaxY.SelectedIndexChanged += new System.EventHandler(cbMaxY_SelectedIndexChanged);

            UpdateSectionBoxSize(SectionPlanePositionType.YMax);
        }

        private void tbMinZ_Scroll(object sender, EventArgs e)
        {
            isScroll = true;
            cbMinZ.SelectedIndexChanged -= new System.EventHandler(cbMinZ_SelectedIndexChanged);
            cbMinZ.Text = GetFrameLabel(VIZCore3DX.NET.Data.Axis.Z, tbMinZ.Value);
            cbMinZ.SelectedIndexChanged += new System.EventHandler(cbMinZ_SelectedIndexChanged);

            UpdateSectionBoxSize(SectionPlanePositionType.ZMin);
        }

        private void tbMaxZ_Scroll(object sender, EventArgs e)
        {
            isScroll = true;
            cbMaxZ.SelectedIndexChanged -= new System.EventHandler(cbMaxZ_SelectedIndexChanged);
            cbMaxZ.Text = GetFrameLabel(VIZCore3DX.NET.Data.Axis.Z, tbMaxZ.Value);
            cbMaxZ.SelectedIndexChanged += new System.EventHandler(cbMaxZ_SelectedIndexChanged);

            UpdateSectionBoxSize(SectionPlanePositionType.ZMax);
        }

        private void cbMinX_SelectedIndexChanged(object sender, EventArgs e)
        {
            isScroll = true;
            tbMinX.Scroll -= new System.EventHandler(tbMinX_Scroll);
            tbMinX.Value = GetFramePosition(VIZCore3DX.NET.Data.Axis.X, cbMinX.Text);
            tbMinX.Scroll += new System.EventHandler(tbMinX_Scroll);

            UpdateSectionBoxSize(SectionPlanePositionType.XMin);

            vizcore3dx.Frame.GridSpace = vizcore3dx.Section.Sections[0].BoundBox;
            vizcore3dx.Update();
        }

        private void cbMaxX_SelectedIndexChanged(object sender, EventArgs e)
        {
            isScroll = true;
            tbMaxX.Scroll -= new System.EventHandler(tbMaxX_Scroll);
            tbMaxX.Value = GetFramePosition(VIZCore3DX.NET.Data.Axis.X, cbMaxX.Text);
            tbMaxX.Scroll += new System.EventHandler(tbMaxX_Scroll);

            UpdateSectionBoxSize(SectionPlanePositionType.XMax);

            vizcore3dx.Frame.GridSpace = vizcore3dx.Section.Sections[0].BoundBox;
            vizcore3dx.Update();
        }

        private void cbMinY_SelectedIndexChanged(object sender, EventArgs e)
        {
            isScroll = true;
            tbMinY.Scroll -= new System.EventHandler(tbMinY_Scroll);
            tbMinY.Value = GetFramePosition(VIZCore3DX.NET.Data.Axis.Y, cbMinY.Text);
            tbMinY.Scroll += new System.EventHandler(tbMinY_Scroll);

            UpdateSectionBoxSize(SectionPlanePositionType.YMin);

            vizcore3dx.Frame.GridSpace = vizcore3dx.Section.Sections[0].BoundBox;
            vizcore3dx.Update();
        }

        private void cbMaxY_SelectedIndexChanged(object sender, EventArgs e)
        {
            isScroll = true;
            tbMaxY.Scroll -= new System.EventHandler(tbMaxY_Scroll);
            tbMaxY.Value = GetFramePosition(VIZCore3DX.NET.Data.Axis.Y, cbMaxY.Text);
            tbMaxY.Scroll += new System.EventHandler(tbMaxY_Scroll);

            UpdateSectionBoxSize(SectionPlanePositionType.YMax);

            vizcore3dx.Frame.GridSpace = vizcore3dx.Section.Sections[0].BoundBox;
            vizcore3dx.Update();
        }

        private void cbMinZ_SelectedIndexChanged(object sender, EventArgs e)
        {
            isScroll = true;
            tbMinZ.Scroll -= new System.EventHandler(tbMinZ_Scroll);
            tbMinZ.Value = GetFramePosition(VIZCore3DX.NET.Data.Axis.Z, cbMinZ.Text);
            tbMinZ.Scroll += new System.EventHandler(tbMinZ_Scroll);

            UpdateSectionBoxSize(SectionPlanePositionType.ZMin);

            vizcore3dx.Frame.GridSpace = vizcore3dx.Section.Sections[0].BoundBox;
            vizcore3dx.Update();
        }

        private void cbMaxZ_SelectedIndexChanged(object sender, EventArgs e)
        {
            isScroll = true;
            tbMaxZ.Scroll -= new System.EventHandler(tbMaxZ_Scroll);
            tbMaxZ.Value = GetFramePosition(VIZCore3DX.NET.Data.Axis.Z, cbMaxZ.Text);
            tbMaxZ.Scroll += new System.EventHandler(tbMaxZ_Scroll);

            UpdateSectionBoxSize(SectionPlanePositionType.ZMax);

            vizcore3dx.Frame.GridSpace = vizcore3dx.Section.Sections[0].BoundBox;
            vizcore3dx.Update();
        }

        private void tbMinX_MouseUp(object sender, MouseEventArgs e)
        {
            vizcore3dx.Frame.GridSpace = vizcore3dx.Section.Sections[0].BoundBox;
            vizcore3dx.Update();
            isScroll = false;
        }

        private void tbMaxX_MouseUp(object sender, MouseEventArgs e)
        {
            vizcore3dx.Frame.GridSpace = vizcore3dx.Section.Sections[0].BoundBox;
            vizcore3dx.Update();
            isScroll = false;
        }

        private void tbMinY_MouseUp(object sender, MouseEventArgs e)
        {
            vizcore3dx.Frame.GridSpace = vizcore3dx.Section.Sections[0].BoundBox;
            vizcore3dx.Update();
            isScroll = false;
        }

        private void tbMaxY_MouseUp(object sender, MouseEventArgs e)
        {
            vizcore3dx.Frame.GridSpace = vizcore3dx.Section.Sections[0].BoundBox;
            vizcore3dx.Update();
            isScroll = false;
        }

        private void tbMinZ_MouseUp(object sender, MouseEventArgs e)
        {
            vizcore3dx.Frame.GridSpace = vizcore3dx.Section.Sections[0].BoundBox;
            vizcore3dx.Update();
            isScroll = false;
        }

        private void tbMaxZ_MouseUp(object sender, MouseEventArgs e)
        {
            vizcore3dx.Frame.GridSpace = vizcore3dx.Section.Sections[0].BoundBox;
            vizcore3dx.Update();
            isScroll = false;
        }
    }
}
```

---

## 9. VIZCore3DX.NET.CameraDataSaver

**Path:** `WinForms/VIZCore3DX.NET.CameraDataSaver/Form1.cs`

```csharp
﻿using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace VIZCore3DX.NET.CameraDataSaver
{
    public partial class Form1: Form
    {
        /// <summary>
        /// VIZCore3DX.NET Control
        /// </summary>
        private VIZCore3DX.NET.VIZCore3DXControl vizcore3dx { get; set; }

        private VIZCore3DX.NET.Data.CameraData cameraData { get; set; }

        public Form1()
        {
            InitializeComponent();

            // VIZCore3DX Module Init
            VIZCore3DX.NET.ModuleInitializer.Run();
            vizcore3dx = new VIZCore3DXControl();
            vizcore3dx.Dock = DockStyle.Fill;
            vizcore3dx.OnInitializedVIZCore3DX += VIZCore3D_OnInitializedVIZCore3D;

            // Panel Control Add
            splitContainer1.Panel2.Controls.Add(vizcore3dx);
        }

        private void VIZCore3D_OnInitializedVIZCore3D(object sender, EventArgs e)
        {
            // 라이선스 서버를 통한 인증
            vizcore3dx.License.LicenseServer("192.168.0.215", 8901);
        }

        /// <summary>
        /// 카메라 데이터 저장 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnCameraSave_Click(object sender, EventArgs e)
        {
            // 카메라 데이터 저장 
            cameraData = vizcore3dx.View.GetCameraData();
            if (cameraData != null)
            {
                MessageBox.Show("현재 화면이 저장되었습니다.");

                #region Console Visual Text
                Console.ForegroundColor = ConsoleColor.Cyan;
                Console.WriteLine("===========================================");
                Console.WriteLine("             Camera Data                   ");
                Console.WriteLine("===========================================");

                // Camera Direction
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.Write("Camera Direction : ");
                Console.ForegroundColor = ConsoleColor.White;
                Console.WriteLine($"X = {cameraData.CameraDirection.X}, Y = {cameraData.CameraDirection.Y}, Z = {cameraData.CameraDirection.Z}");

                // Eye Position
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.Write("Eye Position     : ");
                Console.ForegroundColor = ConsoleColor.White;
                Console.WriteLine($"X = {cameraData.EyePosition.X}, Y = {cameraData.EyePosition.Y}, Z = {cameraData.EyePosition.Z}");

                // Pivot Position
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.Write("Pivot Position   : ");
                Console.ForegroundColor = ConsoleColor.White;
                Console.WriteLine($"X = {cameraData.PivotPosition.X}, Y = {cameraData.PivotPosition.Y}, Z = {cameraData.PivotPosition.Z}");

                // Projection Type
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.Write("Projection Type  : ");
                Console.ForegroundColor = ConsoleColor.Green;
                Console.WriteLine($"{cameraData.ProjectionType}");

                // Up Direction
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.Write("Up Direction     : ");
                Console.ForegroundColor = ConsoleColor.White;
                Console.WriteLine($"X = {cameraData.UpDirection.X}, Y = {cameraData.UpDirection.Y}, Z = {cameraData.UpDirection.Z}");

                // Zoom
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.Write("Zoom Level       : ");
                Console.ForegroundColor = ConsoleColor.Magenta;
                Console.WriteLine($"{cameraData.Zoom}");

                Console.ForegroundColor = ConsoleColor.Cyan;
                Console.WriteLine("===========================================");

                Console.ResetColor();
                #endregion

                return;
            }
        }

        /// <summary>
        /// 카메라 데이터 로드 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnCameraLoad_Click(object sender, EventArgs e)
        {
            if (cameraData == null) return;

            // 카메라 데이터 로드
            // 실제 필요한 카메라 데이터 [ CameraDirection, EyePosition, PivotPosition, ProjectionType, UpDirection, Zoom ]
            vizcore3dx.View.SetCameraData(cameraData);
        }

        /// <summary>
        /// 액션 카메라 데이터 로드 버튼 클릭 이벤트
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnActionLoad_Click(object sender, EventArgs e)
        {
            if (cameraData == null) return;

            // 카메라 액션 이동 시간 지정
            TimeSpan timeSpan = TimeSpan.FromSeconds(Convert.ToInt64(numCameraMoveTime.Value));

            // 카메라 데이터 로드 및 이동 시간 할당
            vizcore3dx.View.SetCameraData(cameraData, timeSpan);
        }
    }
}
```

---

## 10. VIZCore3DX.NET.Snapshot

**Path:** `WinForms/VIZCore3DX.NET.Snapshot/FrmMain.cs`

```csharp
﻿using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace VIZCore3DX.NET.Snapshot
{
    public partial class FrmMain : Form
    {
        public VIZCore3DX.NET.VIZCore3DXControl vizcore3dx { get; set; }

        private VIZCore3DX.NET.Data.SnapshotItem tempSnapshot;

        public FrmMain()
        {
            InitializeComponent();

            VIZCore3DX.NET.ModuleInitializer.Run();

            vizcore3dx = new VIZCore3DXControl();
            vizcore3dx.Dock = DockStyle.Fill;

            vizcore3dx.OnInitializedVIZCore3DX += VIZCore3D_OnInitializedVIZCore3D;

            splitContainer1.Panel2.Controls.Add(vizcore3dx);
        }

        private void VIZCore3D_OnInitializedVIZCore3D(object sender, EventArgs e)
        {
            // ================================================================
            // Example
            // ================================================================
            // 라이선스 파일을 통한 인증
            //vizcore3dx.License.LicenseFile("C:\\Temp\\VIZCore3DX.NET.lic");

            // 라이선스 서버를 통한 인증
            //vizcore3dx.License.LicenseServer("127.0.0.1", 8901);

            // ================================================================
            // License
            // ================================================================
            VIZCore3DX.NET.Data.LicenseResults result = vizcore3dx.License.LicenseServer("192.168.0.215", 8901);
            if (result != VIZCore3DX.NET.Data.LicenseResults.SUCCESS)
            {
                MessageBox.Show(string.Format("LICENSE CODE : {0}", result.ToString()), "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            InitializeVIZCore3DX();
            InitializeVIZCore3DXEvent();
        }

        private void InitializeVIZCore3DX()
        {
            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 차단
            // ================================================================
            vizcore3dx.BeginUpdate();

            // ================================================================
            // 설정 - 툴바
            // ================================================================
            vizcore3dx.ToolbarMain.Visible = true;
            vizcore3dx.ToolbarNote.Visible = false;
            vizcore3dx.ToolbarMeasure.Visible = false;
            vizcore3dx.ToolbarSection.Visible = false;
            vizcore3dx.ToolbarSnapshot.Visible = true;

            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 재시작
            // ================================================================
            vizcore3dx.EndUpdate();
        }
        private void InitializeVIZCore3DXEvent()
        {
            vizcore3dx.Model.OnModelOpenedEvent += Model_OnModelOpenedEvent;
            vizcore3dx.Model.OnModelClosedEvent += Model_OnModelClosedEvent;
            vizcore3dx.Snapshot.OnSnapshotCreated += Snapshot_OnSnapshotCreated;
        }

        private void Model_OnModelClosedEvent(object sender, EventArgs e)
        {
            // Model Close
            tempSnapshot = null;
            listView1.Items.Clear();
        }

        private void Model_OnModelOpenedEvent(object sender, EventArgs e)
        {
            //Model Open
            tempSnapshot = null;
            listView1.Items.Clear();
        }

        private void Snapshot_OnSnapshotCreated(object sender, Event.EventManager.SnapshotEventArgs e)
        {
            // Snapshot Created
            if (vizcore3dx.Snapshot.GetItem(e.ID).Text.Equals("Snapshot"))
            {
                tempSnapshot = vizcore3dx.Snapshot.GetItem(e.ID);
            }
        }

        private void btnAddSnapshot_Click(object sender, EventArgs e)
        {
            // Add Snapshot
            if (vizcore3dx.Model.IsOpen() == false) return;

            AddSnapshotDialog dlg = new AddSnapshotDialog();
            DialogResult dlgResult = dlg.ShowDialog();

            uint ID = 0;

            if (dlgResult == DialogResult.OK)
            {
                if (tempSnapshot != null)
                {
                    ID = tempSnapshot.ID;
                    vizcore3dx.Snapshot.EditSnapshotText(ID, dlg.SnapshotName);
                    tempSnapshot = null;
                }
                else
                {
                    ID = vizcore3dx.Snapshot.Add(dlg.SnapshotName);
                }

                if (ID > 0)
                {
                    ListViewItem listView = new ListViewItem(new string[] { ID.ToString(), vizcore3dx.Snapshot.GetItem(ID).Text });

                    listView1.Items.Add(listView);
                }
            }            
        }

        private void listView1_DoubleClick(object sender, EventArgs e)
        {
            // Restore Snapshot
            if (vizcore3dx.Model.IsOpen() == false) return;

            var selectedItem = listView1.SelectedItems[0].Text;

            vizcore3dx.Snapshot.GetItem(uint.Parse(selectedItem)).Restore();
        }

        private void button1_Click(object sender, EventArgs e)
        {
            // Export Snapshot to JSON File
            if (vizcore3dx.Model.IsOpen() == false) return;

            if (listView1.Items.Count == 0) return;

            //if (vizcore3dx.Snapshot.ExportJson(textBox1.Text)
            if (vizcore3dx.Model.ExportMarkupJson(textBox1.Text, true, true, true, true, true))
            {
                MessageBox.Show("Export Success", "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Information);
            }
            else
            {
                MessageBox.Show("Export Failed", "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }

        private void button2_Click(object sender, EventArgs e)
        {
            // Import Snapshot from JSON File
            if (vizcore3dx.Model.IsOpen() == false) return;

            //vizcore3dx.Snapshot.ImportJson(textBox1.Text);
            vizcore3dx.Model.ImportMarkupJson(textBox1.Text, true, true, true, true, true);

            tempSnapshot = null;
            listView1.Items.Clear();

            if (vizcore3dx.Snapshot.Snapshots.Count == 0) return;

            foreach (var item in vizcore3dx.Snapshot.Snapshots)
            {
                ListViewItem listView = new ListViewItem(new string[] { item.ID.ToString(), item.Text });

                listView1.Items.Add(listView);
            }
        }
    }
}
```

---

## 11. VIZCore3DX.NET.Recording

**Path:** `WinForms/VIZCore3DX.NET.Recording/FrmMain.cs`

```csharp
﻿using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Drawing.Text;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace VIZCore3DX.NET.Recording
{
    public partial class FrmMain : Form
    {
        public VIZCore3DX.NET.VIZCore3DXControl vizcore3dx { get; set; }

        public FrmMain()
        {
            InitializeComponent();
            btnStop.Enabled = false;

            VIZCore3DX.NET.ModuleInitializer.Run();

            vizcore3dx = new VIZCore3DXControl();
            vizcore3dx.Dock = DockStyle.Fill;

            vizcore3dx.OnInitializedVIZCore3DX += VIZCore3D_OnInitializedVIZCore3D;

            splitContainer1.Panel2.Controls.Add(vizcore3dx);
        }

        private void VIZCore3D_OnInitializedVIZCore3D(object sender, EventArgs e)
        {
            // ================================================================
            // Example
            // ================================================================
            // 라이선스 파일을 통한 인증
            //vizcore3dx.License.LicenseFile("C:\\Temp\\VIZCore3DX.NET.lic");

            // 라이선스 서버를 통한 인증
            VIZCore3DX.NET.Data.LicenseResults result = vizcore3dx.License.LicenseServer("192.168.100.252", 8901);


            // ================================================================
            // License
            // ================================================================
            // VIZCore3DX.NET.Data.LicenseResults result = vizcore3dx.License.LicenseFile("C:\\License\\VIZCore3DX.NET.lic");
            if (result != VIZCore3DX.NET.Data.LicenseResults.SUCCESS)
            {
                MessageBox.Show(string.Format("LICENSE CODE : {0}", result.ToString()), "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            InitializeVIZCore3DX();
        }

        private void InitializeVIZCore3DX()
        {
            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 차단
            // ================================================================
            vizcore3dx.BeginUpdate();

            // ================================================================
            // 설정 - 툴바
            // ================================================================
            vizcore3dx.ToolbarMain.Visible = true;
            vizcore3dx.ToolbarNote.Visible = false;
            vizcore3dx.ToolbarMeasure.Visible = false;
            vizcore3dx.ToolbarSection.Visible = false;
            vizcore3dx.ToolbarSnapshot.Visible = false;

            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 재시작
            // ================================================================
            vizcore3dx.EndUpdate();
        }

        private void btnOpenModel_Click(object sender, EventArgs e)
        {
            OpenFileDialog dlg = new OpenFileDialog();
            dlg.Filter = vizcore3dx.Model.OpenFilter;
            if (dlg.ShowDialog() != DialogResult.OK) return;

            vizcore3dx.Model.Open(dlg.FileName);
        }

        private void btnAddModels_Click(object sender, EventArgs e)
        {
            OpenFileDialog dlg = new OpenFileDialog();
            dlg.Filter = vizcore3dx.Model.OpenFilter;
            dlg.Multiselect = true;
            if (dlg.ShowDialog() != DialogResult.OK) return;

            vizcore3dx.Model.Add(dlg.FileNames);
        }

        private void btnCloseModel_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.Model.Close();
        }
        
        private void btnRecord_Click(object sender, EventArgs e)
        {
            bool recordFlag;

            string FfmpegPath = tbFfmpegPath.Text;
            string OutputPath = tbOutputPath.Text;

            bool chkShowCursor = cbShowCursor.Checked;

            if (cbCustom.Checked == true)
            {
                recordFlag = vizcore3dx.StartRecording(chkShowCursor, FfmpegPath, OutputPath);
            }
            else
            {
                recordFlag = vizcore3dx.StartRecording(chkShowCursor);
            }

            if (recordFlag)
            {
                btnRecord.Enabled = false;
                btnStop.Enabled = true;
            }
            
        }
        private void btnStop_Click(object sender, EventArgs e)
        {
            bool recordFlag = vizcore3dx.StopRecording();

            if (recordFlag)
            {
                btnRecord.Enabled = true;
                btnStop.Enabled = false;
            }
        }

        private void cbCustom_CheckedChanged(object sender, EventArgs e)
        {
            if (cbCustom.Checked == true)
            {
                tbFfmpegPath.Enabled = true;
                tbOutputPath.Enabled = true;
            }
            else
            {
                tbFfmpegPath.Enabled = false;
                tbOutputPath.Enabled = false;
            }
        }

        
    }
}
```

---

## 12. VIZCore3DX.NET.Frame

**Path:** `WinForms/VIZCore3DX.NET.Frame/Form1.cs`

```csharp
﻿using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using VIZCore3DX.NET.Data;
using VIZCore3DX.NET.Event;

namespace VIZCore3DX.NET.Frame
{
    public partial class Form1 : Form
    {
        public VIZCore3DX.NET.VIZCore3DXControl vizcore3dx { get; set; }

        public Form1()
        {
            InitializeComponent();

            VIZCore3DX.NET.ModuleInitializer.Run();

            vizcore3dx = new VIZCore3DX.NET.VIZCore3DXControl();
            vizcore3dx.Dock = DockStyle.Fill;
            splitContainer1.Panel2.Controls.Add(vizcore3dx);

            vizcore3dx.OnInitializedVIZCore3DX += VIZCore3DX_OnInitializedVIZCore3DX;
        }

        private void VIZCore3DX_OnInitializedVIZCore3DX(object sender, EventArgs e)
        {
            // ================================================================
            // Example
            // ================================================================
            // 라이선스 파일을 통한 인증
            //vizcore3dx.License.LicenseFile("C:\\Temp\\VIZCore3DX.NET.lic");

            // 라이선스 서버를 통한 인증
            //vizcore3dx.License.LicenseServer("127.0.0.1", 8901);


            // ================================================================
            // License
            // ================================================================
            VIZCore3DX.NET.Data.LicenseResults result = vizcore3dx.License.LicenseFile("C:\\License\\VIZCore3DX.NET.lic");
            if (result != VIZCore3DX.NET.Data.LicenseResults.SUCCESS)
            {
                MessageBox.Show(string.Format("LICENSE CODE : {0}", result.ToString()), "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            InitializeVIZCore3DX();
            InitializeVIZCore3DXEvent();

            // 버튼 초기값 설정
            Data.FrameStyle frameStyle = vizcore3dx.Frame.GetStyle();
            btnFrameLineColor.BackColor = frameStyle.FrameLineStrokeColor;
        }

        private void InitializeVIZCore3DXEvent()
        {
            // Frame Event
            vizcore3dx.Frame.OnFrameCreatedEvent += Frame_OnFrameCreatedEvent;
            vizcore3dx.Frame.OnFrameImportedEvent += Frame_OnFrameImportedEvent;
            vizcore3dx.Frame.OnFrameShownEvent += Frame_OnFrameShownEvent;
            vizcore3dx.Frame.OnFrameHiddenEvent += Frame_OnFrameHiddenEvent;
        }

        private void InitializeVIZCore3DX()
        {
            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 차단
            // ================================================================
            vizcore3dx.BeginUpdate();

            // ================================================================
            // 설정 - 툴바
            // ================================================================
            vizcore3dx.ToolbarMain.Visible = true;
            //vizcore3dx.ToolbarNote.Visible = false;
            //vizcore3dx.ToolbarMeasure.Visible = false;
            //vizcore3dx.ToolbarSection.Visible = false;
            //vizcore3dx.ToolbarSnapshot.Visible = false;

            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 재시작
            // ================================================================
            vizcore3dx.EndUpdate();
        }

        private void Frame_OnFrameCreatedEvent(object sender, EventManager.FrameCreatedEventArgs e)
        {
            Log($"OnFrameCreatedEvent, Frame Count: {e.Frames.Count}");

            UpdateFrameListView();
        }

        private void Frame_OnFrameImportedEvent(object sender, EventManager.FrameImportedEventArgs e)
        {
            Log($"OnFrameImportedEvent, Frame Count: {e.Frames.Count}");

            UpdateFrameListView();
        }

        private void Frame_OnFrameShownEvent(object sender, EventManager.FrameShownEventArgs e)
        {
            Log($"OnFrameShownEvent, Frame Count: {e.Frames.Count}");
        }

        private void Frame_OnFrameHiddenEvent(object sender, EventManager.FrameHiddenEventArgs e)
        {
            Log($"OnFrameHiddenEvent, Frame Count: {e.Frames.Count}");
        }

        private void btnOpenModel_Click(object sender, EventArgs e)
        {
            OpenFileDialog dlg = new OpenFileDialog();
            dlg.Filter = vizcore3dx.Model.OpenFilter;
            if (dlg.ShowDialog() != DialogResult.OK) return;

            vizcore3dx.Model.Open(dlg.FileName);
        }

        private void btnOpenAMFrame_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.Frame.OpenAMFileDialog();
        }

        private void btnOpenTribonFrame_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.Frame.OpenTribonFileDialog();
        }

        private void btnCreateFrame_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.BeginUpdate();

            FrameItem frame = vizcore3dx.Frame.CreateFrame();

            frame.XMargin = 5000.0f;
            frame.YMargin = 5000.0f;
            frame.ZMargin = 5000.0f;

            // X-Axis
            {
                frame.XAxis.Label = "X";
                frame.XAxis.FrameLineLabelTextColor = Color.Red;
                frame.XAxis.FrameLineLabelType = FrameLineLabelType.Custom;
                frame.XAxis.FrameLineStrokePattern = StrokePattern.Dashed;
                frame.XAxis.FrameLineStrokeThickness = 1.0f;

                var xFrameLines = new List<FrameLine>();

                for (int i = 0; i <= 20; i++)
                    xFrameLines.Add(new FrameLine() { ID = i, Offset = i * 5000.0f, CustomLabel = string.Format(" {0} mm ", i * 5000.0f) });

                frame.XAxis.SetFrameLines(xFrameLines);
            }

            // Y-Axis
            {
                frame.YAxis.Label = "LP";
                frame.YAxis.FrameLineLabelTextColor = Color.Green;
                frame.YAxis.FrameLineLabelType = FrameLineLabelType.FrameCoordinate;
                frame.YAxis.FrameLineStrokePattern = StrokePattern.Dashed;
                frame.YAxis.FrameLineStrokeThickness = 2.0f;

                var yFrameLines = new List<FrameLine>();

                for (int i = -10; i <= 10; i++)
                    yFrameLines.Add(new FrameLine() { ID = i, Offset = i * 2000.0f });

                frame.YAxis.SetFrameLines(yFrameLines);
            }

            // Z-Axis
            {
                frame.ZAxis.Label = "Z";
                frame.ZAxis.FrameLineLabelTextColor = Color.Blue;
                frame.ZAxis.FrameLineLabelType = FrameLineLabelType.WorldCoordinate;
                frame.ZAxis.FrameLineStrokePattern = StrokePattern.Dotted;
                frame.ZAxis.FrameLineStrokeColor = Color.Orange;
                frame.ZAxis.FrameLineStrokeThickness = 3.0f;

                var zFrameLines = new List<FrameLine>();

                for (int i = 0; i <= 10; i++)
                    zFrameLines.Add(new FrameLine() { ID = i, Offset = i * 2000.0f });

                frame.ZAxis.SetFrameLines(zFrameLines);
            }

            vizcore3dx.EndUpdate();
        }

        public void Log(string message)
        {
            richTextBox1.SelectionStart = richTextBox1.TextLength;
            richTextBox1.SelectionLength = 0;
            richTextBox1.AppendText($"[{DateTime.Now:HH:mm:ss}] {message}{Environment.NewLine}");
            richTextBox1.ScrollToCaret(); // 최신 로그로 스크롤
        }

        private void btnExportFrame_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            SaveFileDialog dlg = new SaveFileDialog();
            dlg.Filter = "JSON Files (*.json)|*.json|All Files (*.*)|*.*";
            dlg.DefaultExt = "json";
            if (dlg.ShowDialog() != DialogResult.OK) return;

            vizcore3dx.Frame.Export(dlg.FileName);
        }

        private void btnImportFrame_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            OpenFileDialog dlg = new OpenFileDialog();
            dlg.Filter = "JSON Files (*.json)|*.json|All Files (*.*)|*.*";
            if (dlg.ShowDialog() != DialogResult.OK) return;

            vizcore3dx.Frame.Import(dlg.FileName);
        }

        private void btnHasFrame_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            Log($"HasFrame: {vizcore3dx.Frame.HasFrame}");
        }

        private void btnShowAllFrames_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;
            if (vizcore3dx.Frame.HasFrame == false) return;
            
            vizcore3dx.Frame.Visible = true;
        }

        private void btnHideAllFrames_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;
            if (vizcore3dx.Frame.HasFrame == false) return;

            vizcore3dx.Frame.Visible = false;
        }

        private void btnFrameLineColor_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;
            if (vizcore3dx.Frame.HasFrame == false) return;

            ColorDialog dlg = new ColorDialog();
            dlg.AllowFullOpen = true;
            dlg.ShowHelp = true;
            dlg.Color = btnFrameLineColor.BackColor;
            if (dlg.ShowDialog() != DialogResult.OK) return;

            btnFrameLineColor.BackColor = dlg.Color;

            Data.FrameStyle frameStyle = vizcore3dx.Frame.GetStyle();

            frameStyle.FrameLineStrokeColor = dlg.Color;

            vizcore3dx.Frame.SetStyle(frameStyle);
        }

        private void btnClear_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.Frame.Clear();

            UpdateFrameListView();
            UpdateFrameLineListView();
        }

        private void UpdateFrameListView()
        {
            lvFrame.Items.Clear();

            foreach (FrameItem frame in vizcore3dx.Frame.Frames)
            {
                ListViewItem item = new ListViewItem(new string[] { frame.ID.ToString() });
                lvFrame.Items.Add(item);
            }
        }

        private void UpdateFrameLineListView()
        {
            lvFrameLine.Items.Clear();

            FrameAxisItem frameAxis = GetSelectedFrameAxis();
            if (frameAxis == null) return;

            foreach (FrameLine line in frameAxis.GetFrameLines())
            {
                ListViewItem item = new ListViewItem(new string[]
                {
                    line.ID.ToString(),
                    line.Offset.ToString("N2"),
                    line.CustomLabel
                });

                lvFrameLine.Items.Add(item);
            }
        }

        private void lvFrame_SelectedIndexChanged(object sender, EventArgs e)
        {
            int selectedCount = lvFrame.SelectedItems.Count;
            int selectedIndex = (selectedCount > 0 ? lvFrame.SelectedItems[0].Index : -1);
            Log($"selected index changed : {selectedIndex}");

            UpdateFrameLineListView();
        }

        private FrameItem GetSelectedFrame()
        {
            if (lvFrame.SelectedItems.Count <= 0) return null;

            int frameID = int.Parse(lvFrame.SelectedItems[0].SubItems[0].Text);
            FrameItem frame = vizcore3dx.Frame.GetFrame(frameID);

            if (frame == null) return null;
            if (frame.IsDeleted) return null;
            if (frame.IsValid == false) return null;

            return frame;
        }

        private FrameAxisItem GetSelectedFrameAxis()
        {
            FrameItem frame = GetSelectedFrame();
            if (frame == null) return null;

            FrameAxisItem frameAxis = null;

            if (rbXAxis.Checked)
            {
                frameAxis = frame.XAxis;
            }
            else if (rbYAxis.Checked)
            {
                frameAxis = frame.YAxis;
            }
            else if (rbZAxis.Checked)
            {
                frameAxis = frame.ZAxis;
            }

            if (frameAxis == null) return null;
            if (frameAxis.IsValid == false) return null;

            return frameAxis;
        }

        private void btnToggleFrameIsVisible_Click(object sender, EventArgs e)
        {
            FrameItem frame = GetSelectedFrame();
            if (frame == null) return;

            frame.IsVisible = !frame.IsVisible;
        }

        private void btnToggleXYPlaneEnabled_Click(object sender, EventArgs e)
        {
            FrameItem frame = GetSelectedFrame();
            if (frame == null) return;

            frame.IsXYPlaneEnabled = !frame.IsXYPlaneEnabled;
        }

        private void btnToggleYZPlaneEnabled_Click(object sender, EventArgs e)
        {
            FrameItem frame = GetSelectedFrame();
            if (frame == null) return;

            frame.IsYZPlaneEnabled = !frame.IsYZPlaneEnabled;
        }

        private void btnToggleZXPlaneEnabled_Click(object sender, EventArgs e)
        {
            FrameItem frame = GetSelectedFrame();
            if (frame == null) return;

            frame.IsZXPlaneEnabled = !frame.IsZXPlaneEnabled;
        }

        private void rbXAxis_Click(object sender, EventArgs e)
        {
            UpdateFrameLineListView();
        }

        private void rbYAxis_Click(object sender, EventArgs e)
        {
            UpdateFrameLineListView();
        }

        private void rbZAxis_Click(object sender, EventArgs e)
        {
            UpdateFrameLineListView();
        }

        private void btnToggleFrameLineEnabled_Click(object sender, EventArgs e)
        {
            FrameAxisItem frameAxis = GetSelectedFrameAxis();
            if (frameAxis == null) return;

            frameAxis.IsFrameLineEnabled = !frameAxis.IsFrameLineEnabled;
        }

        private void btnClearFrameLines_Click(object sender, EventArgs e)
        {
            FrameAxisItem frameAxis = GetSelectedFrameAxis();
            if (frameAxis == null) return;

            frameAxis.ClearFrameLines();

            UpdateFrameLineListView();
        }
    }
}
```

---

## 13. VIZCore3DX.NET.VIZXtoVIZ

**Path:** `WinForms/VIZCore3DX.NET.VIZXtoVIZ/FrmMain.cs`

```csharp
﻿using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Globalization;
using System.IO;
using System.Windows.Forms;
using VIZCore3DX.NET.Data;
using VIZCore3DX.NET.Event;
using VIZCore3DX.NET.Manager;
using static VIZCore3DX.NET.Manager.SectionManager;

namespace VIZCore3DX.NET.VIZXtoVIZ
{
    public partial class FrmMain : Form
    {
        public VIZCore3DX.NET.VIZCore3DXControl vizcore3dx { get; set; }

        public FrmMain()
        {
            InitializeComponent();

            VIZCore3DX.NET.ModuleInitializer.Run();

            vizcore3dx = new VIZCore3DXControl();
            vizcore3dx.Dock = DockStyle.Fill;
            splitContainer1.Panel2.Controls.Add(vizcore3dx);

            vizcore3dx.OnInitializedVIZCore3DX += VIZCore3D_OnInitializedVIZCore3D;
        }

        private void VIZCore3D_OnInitializedVIZCore3D(object sender, EventArgs e)
        {
            // ================================================================
            // Example
            // ================================================================
            // 라이선스 파일을 통한 인증
            //vizcore3dx.License.LicenseFile("C:\\Temp\\VIZCore3DX.NET.lic");

            // 라이선스 서버를 통한 인증
            VIZCore3DX.NET.Data.LicenseResults result = vizcore3dx.License.LicenseServer("192.168.100.252", 8901);


            // ================================================================
            // License
            // ================================================================
            // VIZCore3DX.NET.Data.LicenseResults result = vizcore3dx.License.LicenseFile("C:\\License\\VIZCore3DX.NET.lic");
            if (result != VIZCore3DX.NET.Data.LicenseResults.SUCCESS)
            {
                MessageBox.Show(string.Format("LICENSE CODE : {0}", result.ToString()), "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            InitializeVIZCore3DX();
        }

        private void InitializeVIZCore3DX()
        {
            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 차단
            // ================================================================
            vizcore3dx.BeginUpdate();

            // ================================================================
            // 설정 - 툴바
            // ================================================================
            vizcore3dx.ToolbarMain.Visible = true;
            vizcore3dx.ToolbarNote.Visible = false;
            vizcore3dx.ToolbarMeasure.Visible = false;
            vizcore3dx.ToolbarSection.Visible = false;
            vizcore3dx.ToolbarSnapshot.Visible = false;

            // ================================================================
            // 모델 열기 시, 3D 화면 Rendering 재시작
            // ================================================================
            vizcore3dx.EndUpdate();
        }

        /// <summary>
        /// VIZX to VIZ 변환
        /// </summary>
        /// <param name="inputFilePath">변환 전 vizx 파일</param>
        /// <param name="outputFilePath">변환 후 저장할 viz 파일</param>
        /// <param name="exeFileName">VIZX to VIZ 변환기 프로그램</param>
        /// <param name="argument">스냅샷 분할 여부를 체크하는 argument</param>
        private void convertVizxToViz(string inputFilePath, string outputFilePath, string exeFileName, string argument)
        {
            if (!System.IO.File.Exists(inputFilePath))
            {
                MessageBox.Show($"File not found : \n{inputFilePath}", "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            string currentPath = Application.StartupPath;
            string convertFilePath = Path.Combine(currentPath, exeFileName);

            ProcessStartInfo startInfo = new ProcessStartInfo();

            /*
             * VIZX to VIZ 사용법
             * 중요!!! : 같은 디렉토리 내에 VIZXMigration.exe 파일과 ShdCore.dll 파일이 존재해야함.
             *
             * 1. 일반적인 사용 방법
             * VIZXMigration.exe -mode VIZX2VIZ -i "변환 전 vizx 파일경로" -o "변환 후 viz 파일 경로"
             *
             * 2. 스냅샷 별로 파일 분할이 필요한 경우
             * VIZXMigration.exe -mode VIZX2VIZ -i "변환 전 vizx 파일경로" -o "변환 후 viz 파일 경로" -export_snapshot_to_viz t
            */


            // CMD 창을 띄우지 않고 백그라운드에서 실행
            if (!cbViewCmd.Checked)
            {
                startInfo.FileName = exeFileName;
                startInfo.Arguments = $"-mode VIZX2VIZ -i \"{inputFilePath}\" -o \"{outputFilePath}\" {argument}";
                startInfo.CreateNoWindow = true;
                startInfo.UseShellExecute = false;
            }
            else
            {
                startInfo.FileName = "cmd.exe";
                startInfo.Arguments = $"/k {exeFileName} -mode VIZX2VIZ -i \"{inputFilePath}\" -o \"{outputFilePath}\" {argument}";
            }

                try
                {
                    bool status = vizcore3dx.EnableWaitForm;
                    Process p = Process.Start(startInfo);

                    vizcore3dx.EnableWaitForm = false;
                    vizcore3dx.ShowWaitForm();
                    vizcore3dx.UpdateWaitForm("Please Wait...", "Processing...");

                    // VIZX to VIZ 변환기가 종료될 때 까지 Wait
                    p.WaitForExit();

                    vizcore3dx.CloseWaitForm();
                    vizcore3dx.EnableWaitForm = status;
                }
                catch (Exception ex)
                {
                    MessageBox.Show($"Error : {ex.Message}");
                }
        }

        private void btnOpenModel_Click(object sender, EventArgs e)
        {
            OpenFileDialog dlg = new OpenFileDialog();
            dlg.Filter = vizcore3dx.Model.OpenFilter;
            if (dlg.ShowDialog() != DialogResult.OK) return;

            vizcore3dx.Model.Open(dlg.FileName);
        }

        private void btnAddModels_Click(object sender, EventArgs e)
        {
            OpenFileDialog dlg = new OpenFileDialog();
            dlg.Filter = vizcore3dx.Model.OpenFilter;
            dlg.Multiselect = true;
            if (dlg.ShowDialog() != DialogResult.OK) return;

            vizcore3dx.Model.Add(dlg.FileNames);
        }

        private void btnCloseModel_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;

            vizcore3dx.Model.Close();
        }

        /// <summary>
        ///  viz 변환된 파일이 저장 될 경로 지정
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnSetConvertPath_Click(object sender, EventArgs e)
        {
            FolderBrowserDialog folderDlg = new FolderBrowserDialog();
            folderDlg.Description = "Please Set Convert Path.";

            if (folderDlg.ShowDialog() == DialogResult.OK)
            {
                convertPath.Text = folderDlg.SelectedPath;
            }
        }

        /// <summary>
        /// VIZX to VIZ 변환기 실행
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void btnConvert_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;
            if (convertPath.Text == "") return;

            DialogResult result = MessageBox.Show("The current file is saved.", "Caution", MessageBoxButtons.OKCancel,MessageBoxIcon.Information);
            if (result == DialogResult.Cancel) return;

            string outputFileName = "output.viz";
            string inputFilePath;
            string outputFilePath = Path.Combine(convertPath.Text, outputFileName);
            string convertExe = "VIZXMigration.exe";
            string argument = "";

            vizcore3dx.Model.SaveFileDialog();
            inputFilePath = vizcore3dx.Model.Files[0];

            // 스냅샷 별로 분할하여 viz 파일들을 저장하는 args : -export_snapshot_to_viz t
            if (cbSnapshotCheck.Checked)
            {
                argument = "-export_snapshot_to_viz t";
            }

            convertVizxToViz(inputFilePath, outputFilePath, convertExe, argument);
        }

    }
}
```

---

## 14. VIZCore3DX.NET.CustomModelTree

**Path:** `WinForms/VIZCore3DX.NET.CustomModelTree/FrmMain.cs`

```csharp
﻿using System;
using System.Collections.Generic;
using System.Reflection;
using System.Windows.Forms;
using VIZCore3DX.NET.Data;
using static VIZCore3DX.NET.Event.EventManager;

namespace VIZCore3DX.NET.CustomModelTree
{
    public partial class FrmMain : Form
    {
        // 더미 노드 키
        private const string DUMMY_NODE_KEY = "DUMMY_NODE";

        // 무한 루프 방지용 (UI 변경 이벤트가 다시 코드를 호출하는 것 방지)
        private bool _isUpdatingUI = false;

        private TreeView _customModelTree;

        public VIZCore3DX.NET.VIZCore3DXControl vizcore3dx { get; set; }

        public FrmMain()
        {
            InitializeComponent();
            InitializeVIZCore3DXControl();
        }

        private void InitializeVIZCore3DXControl()
        {
            VIZCore3DX.NET.ModuleInitializer.Run();

            vizcore3dx = new VIZCore3DXControl();
            vizcore3dx.Dock = DockStyle.Fill;
            vizcore3dx.OnInitializedVIZCore3DX += VIZCore3DX_OnInitializedVIZCore3DX;
            vizcore3dx.Model.OnModelOpenedEvent += VIZCore3DX_OnModelOpenedEvent;

            splitContainer1.Panel2.Controls.Add(vizcore3dx);
        }

        private void VIZCore3DX_OnInitializedVIZCore3DX(object sender, EventArgs e)
        {
            VIZCore3DX.NET.Data.LicenseResults result = vizcore3dx.License.LicenseServer("192.168.100.252", 8901);

            if (result != VIZCore3DX.NET.Data.LicenseResults.SUCCESS)
            {
                MessageBox.Show(string.Format("LICENSE CODE : {0}", result.ToString()), "VIZCore3DX.NET", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            vizcore3dx.BeginUpdate();
            vizcore3dx.ToolbarMain.Visible = true;
            vizcore3dx.ToolbarNote.Visible = false;
            vizcore3dx.ToolbarMeasure.Visible = false;
            vizcore3dx.ToolbarSection.Visible = false;
            vizcore3dx.ToolbarSnapshot.Visible = false;
            vizcore3dx.EndUpdate();
        }

        private void VIZCore3DX_OnModelOpenedEvent(object sender, ModelOpendEventArgs e)
        {
            InitializeCustomModelTree(treePanel);
            LoadRootNode();
        }

        // ====================================================================================
        // Custom Model Tree 생성 및 최적화 설정
        // ====================================================================================
        public void InitializeCustomModelTree(Control targetContainer)
        {
            // 중복 생성 방지
            if (_customModelTree != null) return;

            // 유효한 컨테이너인지 검사
            if (!ValidateContainer(targetContainer))
            {
                MessageBox.Show("Invalid Parent Control.");
                return;
            }

            // 컨트롤 배치 시 불필요한 레이아웃 계산을 일시 중지하여 속도 향상
            targetContainer.SuspendLayout();

            // TreeView Setting
            _customModelTree = new TreeView();
            _customModelTree.Dock = DockStyle.Fill;
            _customModelTree.BorderStyle = BorderStyle.None;
            _customModelTree.ShowLines = true;
            _customModelTree.ShowPlusMinus = true;
            _customModelTree.HideSelection = false;
            _customModelTree.CheckBoxes = true;

            // 대량 노드 렌더링 시 깜빡임(Flicker) 제거를 위한 더블 버퍼링 활성화
            EnableDoubleBuffering(_customModelTree);

            targetContainer.Controls.Add(_customModelTree);
            _customModelTree.BringToFront();

            // 기능별 이벤트 핸들러 연결
            _customModelTree.BeforeExpand += OnNodeExpanding; // 모델 확장 시 로딩
            _customModelTree.BeforeSelect += OnNodeSelecting_Deselect; // 선택 해제 동기화
            _customModelTree.AfterSelect += OnNodeSelected_Select; // 선택 동기화
            _customModelTree.AfterCheck += OnNodeChecked_Visibility; // 체크박스 동기화

            // 레이아웃 계산 재개
            targetContainer.ResumeLayout(false);
        }

        /// <summary>
        /// Root Node 불러오기
        /// </summary>
        public void LoadRootNode()
        {
            if (_customModelTree == null) return;

            _customModelTree.BeginUpdate();
            _customModelTree.Nodes.Clear();

            var roots = vizcore3dx.Object3D.FromFilter(Object3dFilter.ROOT);
            List<TreeNode> nodesBuffer = new List<TreeNode>();

            foreach (var node in roots)
            {
                // 불필요한 null 체크 제거 (CreateTreeNode는 항상 객체를 반환함)
                nodesBuffer.Add(CreateTreeNode(node));
            }

            if (nodesBuffer.Count > 0)
            {
                _customModelTree.Nodes.AddRange(nodesBuffer.ToArray());
            }

            _customModelTree.EndUpdate();
        }

        /// <summary>
        /// 노드 생성
        /// </summary>
        /// <param name="dataNode"></param>
        /// <returns></returns>
        private TreeNode CreateTreeNode(Node dataNode)
        {
            string displayText = !string.IsNullOrEmpty(dataNode.NodeName)
                ? dataNode.NodeName
                : "Node " + dataNode.Index.ToString();

            TreeNode customModelTree = new TreeNode(displayText);
            customModelTree.Tag = dataNode; // 트리노드 태그에 데이터 바인딩
            customModelTree.Checked = dataNode.Visible; // 초기 체크 상태 동기화

            // 자식이 있다면 가짜(Dummy) 노드를 넣어 '+' 버튼 활성화
            if (dataNode.ChildCount > 0)
            {
                customModelTree.Nodes.Add(DUMMY_NODE_KEY);
            }

            return customModelTree;
        }

        /// <summary>
        /// 모델 확장 시 로딩 (지연로딩 방법)
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void OnNodeExpanding(object sender, TreeViewCancelEventArgs e)
        {
            TreeNode parentNode = e.Node;

            // 더미 노드가 존재한다는 것은 아직 자식 로딩이 안 됐다는 의미
            if (parentNode.Nodes.Count == 1 && parentNode.Nodes[0].Text == DUMMY_NODE_KEY)
            {
                _customModelTree.BeginUpdate(); // 확장 시 깜빡임 방지
                parentNode.Nodes.Clear();       // 더미 삭제

                Node parentData = parentNode.Tag as Node;
                if (parentData == null)
                {
                    _customModelTree.EndUpdate();
                    return;
                }

                // 자식 데이터 가져오기
                List<Node> children = vizcore3dx.Object3D.GetChildObject3d(parentData, Object3DChildOption.CHILD_ONLY);
                List<TreeNode> childNodesBuffer = new List<TreeNode>(children.Count);

                // 부모가 체크 해제 상태라면, 자식도 해제 상태여야 함
                bool isParentUnchecked = (parentNode.Checked == false);

                foreach (var childData in children)
                {
                    TreeNode childNode = CreateTreeNode(childData);

                    if (isParentUnchecked)
                    {
                        childNode.Checked = false;
                    }

                    // 불필요한 null 체크 제거 (CreateTreeNode는 항상 객체를 반환함)
                    childNodesBuffer.Add(childNode);
                }

                // 자식 노드 일괄 추가
                if (childNodesBuffer.Count > 0)
                {
                    parentNode.Nodes.AddRange(childNodesBuffer.ToArray());
                }

                _customModelTree.EndUpdate();
            }
        }

        /// <summary>
        /// 선택 동기화 로직(이전 노드의 선택 해제 처리)
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void OnNodeSelecting_Deselect(object sender, TreeViewCancelEventArgs e)
        {
            TreeNode oldNode = _customModelTree.SelectedNode;
            if (oldNode != null)
            {
                Node dataNode = oldNode.Tag as Node;
                if (dataNode != null)
                {
                    vizcore3dx.Object3D.Select(dataNode, false);
                }
            }
        }

        /// <summary>
        /// 새 노드 선택 처리
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void OnNodeSelected_Select(object sender, TreeViewEventArgs e)
        {
            TreeNode newNode = e.Node;
            if (newNode != null)
            {
                Node dataNode = newNode.Tag as Node;
                if (dataNode != null)
                {
                    vizcore3dx.Object3D.Select(dataNode, true);
                }
            }
        }

        /// <summary>
        /// 체크박스 동기화
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void OnNodeChecked_Visibility(object sender, TreeViewEventArgs e)
        {
            // 코드 내부에서 변경한 경우 무한 루프 방지를 위해 이벤트 무시
            if (_isUpdatingUI) return;

            TreeNode uiNode = e.Node;
            Node dataNode = uiNode.Tag as Node;

            if (dataNode == null) return;

            _isUpdatingUI = true;

            // 모델 갱신과 UI 갱신이 동시에 일어날 때 3D 뷰어 렌더링을 잠시 멈춤(결과만 렌더링)
            vizcore3dx.BeginUpdate();
            try
            {
                // 사용자 뷰 상의 Node Visible 설정
                vizcore3dx.Object3D.Show(dataNode, uiNode.Checked);

                // 하위 노드들의 체크박스 UI 동기화 (확장된 노드만)
                ReflectVisibilityToChildren(uiNode, uiNode.Checked);
            }
            finally
            {
                vizcore3dx.EndUpdate();
                _isUpdatingUI = false;
            }
        }

        /// <summary>
        /// 현재 화면에 로딩된 자식 노드들의 체크 상태를 부모와 동일하게 변경
        /// </summary>
        /// <param name="parentNode"></param>
        /// <param name="isVisible"></param>
        private void ReflectVisibilityToChildren(TreeNode parentNode, bool isVisible)
        {
            foreach (TreeNode child in parentNode.Nodes)
            {
                if (child.Text == DUMMY_NODE_KEY) continue;

                child.Checked = isVisible;

                if (child.Nodes.Count > 0 && child.IsExpanded)
                {
                    ReflectVisibilityToChildren(child, isVisible);
                }
            }
        }

        /// <summary>
        /// 컨트롤이 패널종류인지 유효성 검사
        /// </summary>
        /// <param name="ctrl"></param>
        /// <returns></returns>
        private bool ValidateContainer(Control ctrl)
        {
            if (ctrl == null || ctrl.IsDisposed) return false;

            return (ctrl is Panel ||
                    ctrl is SplitterPanel ||
                    ctrl is GroupBox ||
                    ctrl is TabPage ||
                    ctrl is UserControl);
        }

        private void EnableDoubleBuffering(Control control)
        {
            if (System.Windows.Forms.SystemInformation.TerminalServerSession) return;

            PropertyInfo aProp = typeof(Control).GetProperty("DoubleBuffered",
                BindingFlags.NonPublic | BindingFlags.Instance);

            if (aProp != null)
            {
                aProp.SetValue(control, true, null);
            }
        }

        private void btnOpenModel_Click(object sender, EventArgs e)
        {
            OpenFileDialog dlg = new OpenFileDialog();
            dlg.Filter = vizcore3dx.Model.OpenFilter;
            if (dlg.ShowDialog() != DialogResult.OK) return;
            vizcore3dx.Model.Open(dlg.FileName);
        }

        private void btnAddModels_Click(object sender, EventArgs e)
        {
            OpenFileDialog dlg = new OpenFileDialog();
            dlg.Filter = vizcore3dx.Model.OpenFilter;
            dlg.Multiselect = true;
            if (dlg.ShowDialog() != DialogResult.OK) return;
            vizcore3dx.Model.Add(dlg.FileNames);
        }

        private void btnCloseModel_Click(object sender, EventArgs e)
        {
            if (vizcore3dx.Model.IsOpen() == false) return;
            vizcore3dx.Model.Close();
        }
    }
}
```

---

